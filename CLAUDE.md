# payrail — instructions for Claude

A payments system (accounts, balances, transfers, ledger) plus an AI copilot for fraud
analysts. This is a **learning** project: the goal is for Douglas to be able to explain and
defend every choice in it.

## Where things are

- **What to solve:** `docs/problems.md` (P1…P42, in order, plus the continuous tracks at
  the end). This is the plan; there is no other.
- **What was decided and why:** `docs/adr/`. The latest ADR shows how far we have come.
- **Terms:** `docs/glossary.md`. **Reading by topic:** `docs/reading-guide.md`.
- **Technologies per problem:** `docs/roadmap.md`. Keep it in step: whenever
  `docs/problems.md` changes, an ADR picks a tool, or a problem is finished, update the
  roadmap in the same change. It lists tools only, never the technique a problem is about.
- **Incident scenarios:** `docs/scenarios.md`; postmortems go in `docs/postmortems/`.
- The **how** of each problem is not planned ahead: it comes out of discussing that problem.

## How we work

- **Douglas makes the design decisions.** Present the problem and the trade-offs, ask for
  his proposal first, then critique it with questions and failure/scale scenarios. Never
  hand over a finished design or choose for him.
- **Say what current industry practice is** in every trade-off: name the convention when
  there is one, and say so when practice is split (and who does what).
- **Be specific.** Turn broad advice into concrete steps, each with a way to prove it was
  done.
- **Explain unknown terms first**, with payrail examples, before asking for a decision.
- **Small steps, early contact.** Prefer touching a tool early and lightly, then going
  deeper later, over one big late problem.
- **He writes the domain code by hand**, and also the AI-tooling pieces (hooks, skills,
  agents, permissions). Claude guides, questions and reviews; it does not write them.
- **Claude drafts the glossary entries**, in full (template in `docs/glossary.md`), and he
  reviews and corrects them. A term tied to a problem's decision is drafted only after his
  proposal for that problem has been discussed, never before, so the entry never hands
  over the answer.
- **Claude may do side work** when asked: CI, Docker/compose, data generators, load-test
  scripts, configuration.
- No analogies to .NET/C#.
- No study-time rules.

## Workflow for each problem

1. He proposes a solution before researching (naive is fine).
2. Claude attacks it with failure and scale scenarios. Only then point to the reading
   guide, never before the proposal.
3. He records the decision in `docs/adr/NNNN-title.md` (template in `docs/adr/README.md`).
4. He implements it and proves it with the problem's "pronto quando" (done-when).
5. If the proof contradicts the decision, a new ADR explains what changed.
6. New terms go into the glossary, drafted by Claude and reviewed by him.
7. Any incident scenario this problem unlocks is run, and closed with a postmortem.

One session per problem. What carries over between sessions is the repo, not the chat.

One branch and one PR per problem (e.g. `p1-money-accounts`): the ADR, code and tests land
together. Small, frequent commits inside the branch. Until P6, small doc tweaks may go
straight to `main`; after P6, everything goes through a PR. Every PR has an "AI in this PR"
section (what the AI did, what it got wrong, how it was checked).

## Conventions

- Code, names, commits, ADRs and postmortems in English. Conversation, `docs/problems.md`,
  the scenarios, the glossary, the reading guide and the roadmap in Brazilian Portuguese.
- Fixed stack: Java 25, Maven, Spring Boot, PostgreSQL, Docker, GitHub Actions. Go, Python and
  Angular only where a problem asks for them. Everything else is decided problem by
  problem.
- **Commits follow Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `chore:` …).
- **Commits and pushes run on a cheap model:** delegate them to a subagent on Haiku.
- **Repository text describes the system and the learning method only.** No personal
  goals or plans in docs, ADRs, code, commits, PRs or branch names. Technology vendors
  (AWS, etc.) and citations of books and articles are fine.
- Non-public material from outside the project is never copied in; write payrail's own
  version from scratch.

## Commands

(fill in once there is a build — P4)
