# Working instructions

## Delivery protocol

Every implementation task satisfies four conditions:

1. **A branch per task**, created before the first edit, its name announced up front (`fix/…`, `feat/…`).
2. **Clean integration** — small self-contained commits. Propose each commit message in the chat and wait for an explicit go before running the command; the approval popup covers the chat, so a proposal made in the same turn as the call is unreadable.
3. **Explainable in a few sentences** — close each branch with a summary: what changed, why, what was verified and how, what stays open. A unit of work too large to summarise that way is split into several branches.
4. **The specs kept in step** — `docs/design/2-spec.md`. Every commit proposal opens with an explicit spec verdict, "nothing" or "adjusted at §X", *verified by reading the file*, never assumed. The verdict stays in the chat proposal.

A commit message states every change the commit carries, not only the changes to the code.

**Drill before and after.** Before implementing, ask what is understood of the problem; after, what is understood of the change. Ask diagnostic questions and wait for answers rather than pre-empting them with the explanation. This stays conversational — never written up as a file or a commit.

## Domain methods

A domain method (hedging, pricing, risk, balancing, forecasting, market or grid rules) comes from the trade, not from memory. Before proposing one, check it on the web, in primary sources and research papers where they exist, and cite what was read. A method that stays unverified is labeled as such.

## Language

The working language is English: commit messages, branch names, code identifiers, comments and docstrings.
The domain language may differ: the design documents and user-facing messages follow the domain.

## The design documents

`docs/design/README.md` describes the five design documents — ADR, spec, backlog, measurements, known issues — and the rule that the spec is the target. Read it before writing in any of them.

`5-known-issues.md` entries are verified against the code before being trusted.

### Writing them

- Intelligibility is a requirement, not a style: a reader new to the project understands every entry without the conversation that produced it. An entry that needs its author to explain it is rewritten. A Context lays out the situation — the things involved, by full name, and how they come to be in that state — before the problem, and the problem comes last.
- Short, simple sentences. A list, a two-column table or a diagram replaces a paragraph. Diagrams read left to right in pipeline order, with arrows in the real direction of the edge.
- A concept is defined before it is used: no forward reference.
- Names are the code's. Function names in tables are welcome: a name that can be grepped shows when the text has gone stale.
- Sentences are positive. A negation implies an explanation the text does not give.
- The spec holds the target and its rules. The reason for a rule goes to `1-adr.md`, a measurement to `4-measurements.md`.
- The spec refers to no other document, with one exception. A question not yet decided is a note `> **À revoir.**` in the section it concerns, whose only content is a link to its Open entry in `1-adr.md`, by the entry's exact title; the question is developed in the ADR alone, and when the entry is accepted, its rule replaces the note.
- ADR numbers form one sequence: a new entry takes the next number.
- The spec describes the system whatever the configuration of a run.
- A gap between the spec and the code becomes an entry of `3-backlog.md`. An entry states the change and its reason, and comes from a finding or a measurement, not from advice.
- A figure cited in an issue or a decision names the `4-measurements.md` entry it comes from (`M7`). A run whose figures are cited gets an entry, with the path of its trace.
