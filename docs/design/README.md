# Design

Accumulating requirements for the pavlos runtime, and the decisions taken so far.

Requirements here are **derived from filled specifications in
[zygos](https://github.com/neotherapper/zygos)**, not from impressions of project READMEs. A
requirement whose source is "I read the front page" is a requirement that will be wrong in a way that
reads as right.

## Decided

| # | Decision | Rests on | Where |
|---|---|---|---|
| 1 | Two repositories: a runtime with no domain content, and domain apps in their own repos | The Temper → Katagami/Crucible pattern, read directly. A runtime carrying two unrelated domains is the evidence it is a runtime | `DESIGN.md` §3 |
| 2 | Prevention at the runtime layer, evolvability at the app layer | exo and Temper are not competing answers to one question; they answer two questions at different layers. exo's own argument for a minimal trusted substrate is the argument for the split | `DESIGN.md` §4 |
| 3 | The log is the program — build on that invariant | Three projects with no shared authors converge on it. Reproducibility, cost and provability fall out of one property rather than three subsystems | `DESIGN.md` §5 |
| 4 | zygos is the pilot app, not a privileged one | It is the app where being wrong is cheapest. Prove the pattern there before a dependent project rests on it | `DESIGN.md` §3 |

## Open

The build strategy (`DESIGN.md` §7, D1) is the decision everything else waits on, and it is
**deliberately deferred** until zygos has 4–5 filled specifications. The three options differ by
roughly a year of work, and the Primitives and Boundaries tables are exactly the information needed
to choose between them.

## Requirements harvested so far

Sourced from the one specification currently filled. This table is thin on purpose — it grows as
zygos ships, and padding it from README impressions would defeat the point of waiting.

| # | Requirement | Derived from | Confidence |
|---|---|---|---|
| R1 | A state inventory is part of the design, not documentation of it: for every category of state, where it lives and which resets it survive | exo's inventory table. The operating rules fall out of the table rather than needing separate invention | High — read directly |
| R2 | Exactly one resettable layer, named explicitly | exo. Multiple partially-resettable layers make "what survives?" unanswerable, and unanswerable-at-design-time becomes wrong-at-3am | High |
| R3 | Rollback needs a log that rollback cannot reach | exo. An undo that erases the evidence of what was undone produces an agent that repeats the failure. Generalises past self-modifying agents to any retry loop over a mutable resource | High |
| R4 | Durable mutations route through named, schema'd operations — a bypass path is a hole in the record | exo. Auditability requires a chokepoint; it is not obtainable by logging harder | High |
| R5 | The trusted layer stops before any decision requiring semantics | exo's containment argument: admitting one semantic decision drags the rest in, and the trusted layer stops being small enough to trust | High |
| R6 | Instrumentation must be distinguished from enforcement in the design, per mechanism | exo instruments thoroughly and gates nothing. The gap is invisible unless the question is asked per mechanism | High |
| R7 | A guarantee stated in structural language must actually be structural, or be documented as the configuration default it is | exo states a safety property structurally on three documentation surfaces and qualifies it as a default in a footnote of a fourth | High |
| R8 | Compaction must preserve provider prefix reuse — the summarisation call has to be a genuine prefix-extension of the warm request | DeepSeek Harness. **Read from design notes, not yet written up as a specification** | Medium — pending the dsh spec |

## Limits of this record

- **One filled specification.** Seven of eight requirements derive from exo alone, so the set is
  shaped by one project's concerns. Temper, RLM, dsh and OpenClaw will move it.
- **R8 is ahead of its source.** It comes from reading two dsh design notes directly, but no dsh
  specification exists yet. It is recorded so it is not lost, marked so it is not trusted.
- **No Axis B requirements at all.** The decision-support archetype in `DESIGN.md` §6 needs them and
  has none, because nothing surveyed so far addresses Axis B. That absence is a finding, not an
  oversight — but it means half the intended app surface currently has no requirements behind it.
- **Nothing here has been tested against an implementation.** These are requirements read out of
  other people's documentation. None has survived contact with a build.
