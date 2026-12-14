# Topic 1 — Who I Am: My Opening Story

*"Tell me about yourself" opens almost every interview. Learn the chain, not the words. Speak slowly: slow English sounds confident.*

*How to use the cards: read the heading, say your answer out loud, then open the card and check.*

---

## 1. The chain

**The picture to remember:** inside the product → its edges → the problems at the edges → consistency and reliability → easy to support → the next team.

| # | Keyword | What you say | Bridge to the next link |
|---|---|---|---|
| 1 | **Engineer** | About 20 years in IT, 18 as a developer. Master's degree in engineering (NSTU). | — |
| 2 | **Core** | 2014: BrandMaker's team in Russia, the core of the product. 2016: moved to Karlsruhe. | *"So I learned the product from the inside."* · *"That move defined the next ten years of my career."* |
| 3 | **Integration** | Integration team: connecting the product to the systems of customers like IKEA, Amazon and Deutsche Bank. I designed the distributed systems. REST/SOAP, events (webhooks, JMS, Kafka), SFTP; JPA, Hibernate, Liquibase. | *"Distributed systems are where the hard problems are…"* |
| 4 | **Hard cases** | Many systems, every team looks only at its own part. I was the one who followed the logic end to end. | *"That's how I got deep into two areas…"* |
| 5 | **Consistency and reliability** | Java base: collections, concurrency, generics, class design; Spring, JPA, Hibernate. Consistency: in the database and between systems. Reliability: handle failures without overloading a service, on the client and on the server. | *"And I build systems that are easy to support…"* |
| 6 | **Easy to support** | Validations and clear status information, so business users can see and fix problems themselves. | *"I also grew as a colleague…"* |
| 7 | **Last one kept → Next** | Product closed, all European teams closed, I was the last developer kept. Now looking for… Observability is my next step. | — |

If you lose your place: think of the next keyword, say its bridge sentence, and the story continues.

---

## 2. Full version, link by link (about 3 minutes at a calm pace)

### 1 · Engineer
<details><summary>Show answer</summary>

I'm a Java backend developer with about twenty years in IT, eighteen of them as a developer.
I have a Master's degree in engineering from Novosibirsk State Technical University.

</details>

### 2 · Core
<details><summary>Show answer</summary>

In 2014 I joined BrandMaker's development team in Russia and worked on the core of the product,
the administration module: users, permissions and groups.
So I learned the product from the inside.
In 2016 I moved to the headquarters in Karlsruhe, and that move defined the next ten years of my career.

</details>

### 3 · Integration
<details><summary>Show answer</summary>

There I joined the integration team. We extended the product and connected it with the systems
of large international customers like IKEA, Amazon and Deutsche Bank.
The team was small, so I didn't only write code.
I designed these distributed systems: the data models and the communication flows.

Our services talked to other systems in many ways:
synchronous calls over REST and SOAP,
event-driven communication with webhooks, JMS and later Kafka,
and file exchange over SFTP.
On the data side, we worked with JPA, Hibernate and Liquibase.
We also moved our components from a big JEE monolith to Spring-based microservices running in Docker.

</details>

### 4 · Hard cases
<details><summary>Show answer</summary>

Distributed systems are where the hard problems are: many systems are involved,
and each team looks only at its own part.
When nobody could find the cause, I was the person who followed the logic from start to end and found where it really broke.

</details>

### 5 · Consistency and reliability
<details><summary>Show answer</summary>

That's how I got deep into two areas: data consistency and reliability.

It all stands on a strong Java base:
collections, concurrency, generics, and class design,
plus the Spring ecosystem, with JPA and Hibernate.

On consistency, I worked on two levels.
Inside the database, I dealt with race conditions.
I know where isolation levels help, and where you need more, like locking or a unique constraint.
Between systems, there is no shared transaction.
So I solved dual writes with the outbox pattern.
It gives at-least-once delivery, so duplicates must be handled.
Where possible, I made the calls idempotent.

On reliability, for instance: how to handle failures without overloading a service.
On the client side: exponential back-off with jitter, circuit breakers, and retry budgets.
On the server side: back-pressure and load shedding.

</details>

### 6 · Easy to support
<details><summary>Show answer</summary>

And I build systems that are easy to support:
clear validations and status information, so business users can see what went wrong and often fix it themselves.

</details>

### 7 · Last one kept → Next
<details><summary>Show answer</summary>

I also grew as a colleague: I mentored juniors, and I learned to disagree openly but respectfully.
This year the owners closed the BrandMaker product and all teams in Europe,
and I was the last developer they kept.
Now I'm looking for a team that takes on hard problems,
where I can use my experience to make systems reliable,
and where I can keep growing: I'd like to go deeper into distributed systems and the cloud.

I work with metrics in Micrometer, Prometheus and Grafana,
and observability is the area where I want to go deeper next.

I'm happy to go deeper into any of these topics.

</details>

---

## 3. Short version (30 seconds)

For a recruiter call, or when they say "briefly, please".

### Tell me about yourself, briefly
<details><summary>Show answer</summary>

I'm a senior Java backend developer with about twenty years in IT.
I spent twelve years with the BrandMaker product: first on the core platform,
and since 2016 in Germany on distributed systems.
I designed distributed systems that connected the platform with the systems of enterprise customers
like IKEA, Amazon and Deutsche Bank, and I'm the person who solves the problems that cross many systems.
This year the owners closed the product and all European teams, and I was the last developer they kept.
Now I'm looking for my next long-term role, starting in January.

</details>

---

## 4. Why are you leaving?

### Why are you leaving?
<details><summary>Show answer</summary>

The company was bought by an American owner.
This year they decided to discontinue the BrandMaker product and close all development teams in Europe:
the Russian, Bulgarian and German teams.
While the teams were being reduced, I was kept until the very end.
I was the last developer of all those teams.
My contract ends in December, and my reference letter is excellent. I'm happy to share it.

</details>

### What do you think about the decision?
<details><summary>Show answer</summary>

Honestly, it's a decision I wouldn't have made. We had strong enterprise customers.
But it was the owners' decision, and for me it's a natural moment for the next step.

</details>

### Likely follow-ups

### Why were you kept until the end?
<details><summary>Show answer</summary>

I knew these distributed systems end to end, across the modules and the customers' systems.
So I was needed until the end.

</details>

### Are you working at the moment?
<details><summary>Show answer</summary>

My contract runs until the end of December, and I'm on garden leave until then.
I'm using the time for my job search and to refresh my skills.

</details>

### When can you start?
<details><summary>Show answer</summary>

In January 2027.

</details>

---

## 5. What not to say, and why

- **No criticism of the owners.** No "private equity story", no "short-term cost cutting", no cancelled customers. Even a sympathetic interviewer will wonder how you'll talk about *their* company one day. "I was the last one kept" is a stronger message than any complaint.
- **No guessing about the owners' reasons.** You don't know them, and guessing sounds bitter.
- **No "Russian bear" joke.** Jokes about nationality are risky, and "quiet" sounds like a communication weakness. Your focused, quiet style belongs in Topic 6, framed as a strength.
- **No promotion date.** Your reference letter and your story should never show two versions of your title.

---

## 6. Still to fill

- [ ] **What's next:** the last sentence of the full version is a placeholder. Replace it with what you really want (type of work, type of company).
- [ ] **Practice:** say the full version out loud once a day. Record it once and listen. Target: no long pauses between links.
