![Suren, Senior Software Engineer — Java, distributed systems and applied AI. A request trace spans the web client, API and database.](./trace.svg)

> **What happens if the transfer succeeds, but the response never reaches the customer?**

I’m **Suren**, a senior software engineer with 9+ years of experience building backend systems for financial applications. I work mostly with **Java, Spring Boot, Kafka, PostgreSQL and AWS**.

I like questions like the one above because they follow me from the database to the user interface. Can the customer safely retry? Can the team on call tell whether the money moved?

## Nine years later, back to BankingApp

I built [BankingApp](https://github.com/survi218/BankingApp) when I was learning Spring. The original used Java 8 and Thymeleaf. I’m revisiting it now, one feature at a time, and keeping the original around so you can compare the two.

The first working preview connects a [Java 25 and Spring Boot API](https://github.com/survi218/banking-app-api/pull/1) to an [Angular dashboard](https://github.com/survi218/banking-app-web/pull/1). It shows balances from a PostgreSQL database seeded with sample accounts.

**Next up** · [Safe retries and transaction rollback](https://github.com/survi218/BankingApp/issues/5) · [Fraud detection and human review](https://github.com/survi218/BankingApp/blob/master/FRAUD.md)

## What I’m exploring in AI

I’m designing a [read-only banking assistant](https://github.com/survi218/BankingApp/issues/8) with Spring AI. My first test question is *“How did my restaurant spending change over the last three months?”* The backend checks permissions and calculates the totals. The model’s job is to explain the difference.

---

[Project roadmap](https://github.com/survi218/BankingApp/blob/master/ROADMAP.md) · [Release plan](https://github.com/survi218/BankingApp/blob/master/RELEASES.md) · [More repositories](https://github.com/survi218?tab=repositories)
