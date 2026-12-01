Да, ты понял правильно. Стриму не важно, что внутри `load` есть внешний вызов. Важно только одно: что делает сам вызов `load` на потоке стрима. `@Async`-метод не делает I/O, а только кладёт задачу в пул и сразу возвращает future. Поэтому шаг стрима занимает микросекунды, а I/O идёт на `@Async` пуле.

Варианты от безопасного к плохому:

**1. Правильно: стартуем всё, потом ждём без блокировки**
```java
List<CompletableFuture<Price>> futures = ids.stream().map(pricing::load).toList();
return CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new))
    .thenApply(v -> futures.stream().map(CompletableFuture::join).toList());
```

**2. Коллега заменил на `parallelStream()` — бесполезно, но не опасно**
```java
ids.parallelStream().map(pricing::load).toList();
```
- Потоки common pool только раздают задачи в `@Async` пул, это быстро и без I/O.
- Выигрыша нет, потому что раздача и так мгновенная. Добавляются только накладные расходы на разбиение стрима.
- Ничего не ломается, пока `load` действительно `@Async`.

**3. `join` в том же стриме — всё последовательно**
```java
ids.stream().map(pricing::load).map(CompletableFuture::join).toList();
```
Стрим стартует один `load`, ждёт его, потом стартует следующий.

**4. Коллега «чинит» вариант 3 через `parallelStream()` — плохо**
```java
ids.parallelStream().map(pricing::load).map(CompletableFuture::join).toList();
```
- Потоки common pool блокируются в `join`.
- Параллельность ограничена числом ядер, а не размером `@Async` пула.
- Общий пул JVM занят ожиданием, и тормозят все остальные его пользователи.

**5. `load` на самом деле не асинхронный — твоя главная опасность**

Так бывает в двух случаях:
- кто-то убрал `@Async` или переписал `load` синхронно;
- `load` вызывается из того же класса (`this::load`). Тогда вызов идёт мимо прокси, и `@Async` молча не работает.

```java
ids.stream().map(this::load).toList();          // I/O на вызывающем потоке, по одному
ids.parallelStream().map(this::load).toList();  // блокирующий I/O на common pool — классическая ошибка
```

Код при этом выглядит так же, как вариант 1. Разница только в том, что делает `load`.

**Как защитить код от коллеги:**
- Писать тип явно: `List<CompletableFuture<Price>> futures = ...`. Тогда видно, что в списке future, а не готовые значения.
- Держать два шага раздельно: сначала собрать future, потом `allOf`.
- Правило для code review: шаг, который блокирует (`join`, синхронный I/O), никогда не должен стоять в `parallelStream()`.

Ещё одно реальное ограничение — размер fan-out. 10 000 id дают 10 000 задач в `@Async` пуле: очередь и rejection policy начинают играть роль. Это уже тема тюнинга пула.

Коротко, а подробно разберём потом.

**`parallelStream()` + синхронный `load` в `map` — опасно:**
```java
ids.parallelStream().map(id -> loadSync(id)).toList();
```
- Блокирующий I/O идёт на `ForkJoinPool.commonPool()`.
- Параллельность примерно равна числу ядер, а не числу запросов. На 8 ядрах ~8 одновременных вызовов, остальные ждут.
- Пока запросы идут, common pool занят на всю JVM: тормозят чужие parallel streams и `supplyAsync` без executor.
- На тестах с маленьким списком всё работает. Проблема видна только под нагрузкой.

**Обёртка в future — зависит от того, передан ли executor:**
```java
ids.stream().map(id -> CompletableFuture.supplyAsync(() -> loadSync(id))).toList();           // ❌ тот же common pool
ids.stream().map(id -> CompletableFuture.supplyAsync(() -> loadSync(id), ioPool)).toList();   // ✅ свой пул для I/O
```
Второй вариант — нормальный способ. Это то же самое, что `@Async`, только без Spring: свой пул для I/O, все задачи стартуют сразу, потом `allOf`.

**Обёртка в future + `parallelStream()`** — `parallel` здесь лишний: раздача задач и так мгновенная. Он не опасен, только если executor передан явно.