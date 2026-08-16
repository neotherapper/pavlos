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
| R9 | Every prevention mechanism carries a recovery backstop sized to its residual, and the backstop is automatic | Temper's hot-swap protocol, `docs/AGENT_GUIDE.md` §12: verification and shadow test run first, and step 5 is *"If production degrades: automatic rollback."* Shadow tests run against test cases, and a test suite is finite — the backstop exists because the proof cannot be complete | High — read at source, `2f43ece` |
| R10 | Evolvability is graduated by *what* changes, not by which layer owns it | Temper's three tiers: compiled actor code needs redeploy; transition tables hot-swap as data; query plans and cache TTLs are moved by autonomous optimizer actors. Three rigidity levels inside one runtime, which is finer than a binary runtime/app split | High — read at source |
| R11 | Verification must be classified by whether it **gates** or only **reports**, per mechanism | exo and Temper invert on exactly this: exo instruments thoroughly and acts on none of it automatically; Temper has all four rigor rungs with three of four gating. Same rigor vocabulary, opposite enforcement posture — invisible unless the question is asked per mechanism | High — R6 confirmed by a second, opposite case |
| R12 | Shadow evaluation against the currently-running version, blocking promotion on mismatch | Temper compares old and new transition tables before swapping. This is precisely the canary path exo's own documentation names as a gap it does not have — one project's stated absence built by another | High |

## A correction worth keeping visible

An earlier version of `DESIGN.md` §4 framed exo and Temper as clean mirror images — exo recovers,
Temper prevents, split by layer. That was wrong, and it was wrong in the most dangerous way
available: it was *tidier* than the truth, so it read as insight.

Temper composes recovery *into* its prevention path (R9). The corrected principle is stronger than
the neat one: prevention-only is not available at any layer, because verification is finite.

It was caught by an independent fidelity review in zygos that re-fetches pinned sources and checks
whether non-quoted claims are backwards — not whether sections are present. **A presence-checking
guard would have passed the wrong version.** That is the concrete case behind zygos's ADR-0001, and
it is the reason D5 cannot be answered with "the runtime validates the schema."

## Limits of this record

- **Two filled specifications.** The set is now shaped by exo and Temper — the two most extreme
  positions in the field, which is good for bracketing and bad for representativeness. RLM, dsh and
  OpenClaw will move it, probably by adding requirements neither extreme generates.
- **R8 is ahead of its source.** It comes from reading two dsh design notes directly, but no dsh
  specification exists yet. Recorded so it is not lost, marked so it is not trusted.
- **Economics is not empty, but it is not what was predicted either.** Temper has real
  cost-optimisation work aimed at its own backend — query plans, cache TTLs — and nothing addressing
  LLM token economics. So across two specifications, dsh remains the only project treating token cost
  as a design property. That makes R8 more load-bearing, not less, and it is currently the weakest
  requirement in this table.
- **No Axis B requirements at all.** The decision-support archetype in `DESIGN.md` §6 needs them and
  has none, because nothing surveyed so far addresses Axis B. That absence is a finding rather than an
  oversight — but it means half the intended app surface has no requirements behind it.
- **R9–R12 are one project's answers.** Temper is a pre-release at 0.1.0 with an unfrozen API. That
  these mechanisms are documented is verified; that they work as documented is not, and no
  implementation was run.
- **Nothing here has been tested against an implementation.** These are requirements read out of
  other people's documentation. None has survived contact with a build.
