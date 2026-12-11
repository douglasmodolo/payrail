# payrail

A payments system (accounts, balances, transfers, ledger) with an AI copilot for
fraud analysts, built from scratch as a hands-on lab for backend and distributed-systems
engineering.

The goal is learning: every design choice here is made deliberately, measured under load
or under failure, and recorded with its trade-offs.

- **What the system must solve:** [`docs/problems.md`](docs/problems.md)
- **Why each decision was made:** `docs/adr/` (Architecture Decision Records)
- **Incident scenarios:** [`docs/scenarios.md`](docs/scenarios.md)
- **Terms:** [`docs/glossary.md`](docs/glossary.md)
- **Reading by topic:** [`docs/reading-guide.md`](docs/reading-guide.md)
- **Technologies per problem:** [`docs/roadmap.md`](docs/roadmap.md)

## Stack decided up front

Java 25 · Maven · Spring Boot · PostgreSQL · Docker · GitHub Actions. Go, Python and Angular where
a problem asks for them. Everything else is decided problem by problem.
