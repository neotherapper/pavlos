# Research Records

One record per harness. Format and rules: [`../../DESIGN.md`](../../DESIGN.md) §4–§5.

## Target list

Existence and descriptions verified 2026-08-16 by reading each repository directly. Descriptions are
one-line orientation, not findings.

**The guess column is a guess.** Nothing in it may be promoted into a record's frontmatter. A
hypothesis copied into a field that reads as data is `relayed` wearing `primary` — the exact failure
[`ADR-0001`](../adrs/ADR-0001-provenance-as-required-field.md) exists to prevent. Every record
re-derives its own `axis` from the sources, and the guess is scored afterwards.

### Named targets

| Harness | Language | One line | Axis — *guess, not data* | Status |
|---|---|---|---|---|
| **pi** | ? | Named by the owner; needs identification before research — several projects use this name. **Lead:** exo's README names "Pi" alongside OpenClaw and Hermes, placing it in the personal-runtime class. Not enough to identify a repo. Ask George when pi is next up, not before | ? | `blocked-on-disambiguation` |
| **OpenClaw** | ? | Self-hosted always-on personal agent running inside chat apps | ? | `not-started` |
| **exo** (`exoharness/exo`) | Rust + TypeScript | Harness the agent can rewrite at runtime. Trusted substrate (event log, artifacts, secrets, sandboxes) split from a swappable executor that owns the model loop; sandbox filesystem is the one resettable layer; the append-only log survives rewind so a rolled-back agent knows what it already tried | ~~A?~~ → **A, partial** — recoverability, not soundness | [**`done`**](harnesses/exo.md) |
| **DeepSeek Harness** (`dsh`) | TypeScript | *"Everything is a Plugin"* — plugin architecture on Cordis, spatiotemporal composability. **Developer preview; breaking changes expected** | ? | `not-started` |
| **Temper** (`nerdsane/temper`) | Rust | Verified operating layer for agents; specs verified by an SMT → model-checking → simulation → property-testing cascade before deployment. **0.1.0 pre-release**. Note: its README states it is *"Not the runtime the agent runs in"* — in scope for the lab's purpose, outside `DESIGN.md` §1's definition | **A** | `next` |
| **RLM** (`alexzhang13/rlm`) | Python | Recursive Language Models — context and prompts as objects in a code environment; the model issues sub-calls to itself as executable code rather than JSON tool calls | neither — *needs derivation; the README does discuss isolation (`exec` vs Docker vs Modal), which is structural risk* | `not-started` |

### Discovery source

**`RyanAlberts/best-of-Agent-Harnesses`** — *"a curated list of AI agent harnesses, orchestration
frameworks, and harness techniques for reliable agentic systems."* Its framing is worth quoting:
*"a model answers; an agent acts. An agent harness is the runtime that turns one into the other."*

Twelve categories, which are themselves a useful taxonomy of the problem space:

1. Progressive disclosure harnesses
2. Coding agent products (IDEs, CLIs, full suites)
3. Coding harness configs and SDKs
4. Personal agent runtimes
5. Frameworks
6. Multi-agent and orchestration
7. Plugins, MCPs, CLI tools
8. Memory and state
9. Evaluation and benchmarking harnesses
10. Observability and eval-ops
11. Research and task-specific harnesses
12. Libraries and SDKs

Use it to extend the target list. **It is a source, not a subject** — do not write a record for the
list itself.

### Candidates surfaced by that list

Not yet triaged. Recorded so they aren't rediscovered.

| Category | Candidates |
|---|---|
| Progressive disclosure | Headroom, agents.md, awesome-cursorrules |
| Coding harness SDKs | Claude Agent SDK, SWE-agent, GStack |
| Personal runtimes | OpenClaw, Hermes, Khoj |
| Frameworks | LangChain, LangGraph, browser-use |
| Multi-agent | MetaGPT, AutoGen, CrewAI |
| Memory | Mem0, Cognee, Claude-mem |
| Evaluation | SWE-bench, WebArena, inspect_ai |

## Triage order

Depth over coverage. First three, and why:

1. ~~**exo**~~ — done. The most extreme position on self-modification. It turned out to sharpen the
   question differently than expected: exo does not make the system unbreakable, it makes it
   recoverable, and those are separable properties that both get called safety.
2. **Temper** — next. The opposite extreme: capabilities must be *proved* before they run. The
   bracket to test is **prevents entering a broken state** (Temper) versus **restores from one**
   (exo).
3. **RLM** — sidesteps the tool-calling frame entirely. Useful precisely because it does not fit the
   others' shape.

Then DeepSeek Harness for the plugin-composability angle, and OpenClaw for the always-on personal
runtime case.

> **`_template.md` is the one file here whose defects compound.** A wrong record is one wrong record.
> A stale template produces every subsequent record wrong in the same way — and consistently enough
> that the error reads as intentional. When a frontmatter field or a section changes, the template is
> the edit that must not be skipped. Observed: `kind`, `commit` and `license` were added to
> `DESIGN.md` §4 and used in the exo record while the template still lacked all three.

## Conventions in flight

Two practices adopted while writing the exo record, ahead of any ADR. Both are candidates for one
once three records can be cited.

| Practice | Why | Status |
|---|---|---|
| **Pin `artifact_url` to a commit SHA, not a branch ref** | `DESIGN.md` §5 asks for a durable `url` plus the retrieved file. A `main` ref changes content silently *and still resolves*, so no link check catches the drift. A SHA is the only ref that means what `artifact_url` is for | In use; ADR pending |
| **`kind` frontmatter field** | Temper's README denies being the runtime the agent runs in; RLM replaces the model call rather than running a loop; exo's own spec defines *harness = exoharness + executor*. Without `kind`, the comparative map compares things that are not comparable. Dissolves Q2 rather than answering it | Provisional on exo; ADR held until three records |

## Open questions for the lab

| # | Question | State |
|---|---|---|
| Q1 | Which harnesses address Axis B (factual truth) at all, versus assuming the model handles it? | exo: not at all, and does not raise the question |
| Q2 | Is "harness" one thing, or several unrelated things sharing a word? | Being dissolved rather than answered — see `kind` above. exo's own spec already treats the word as a composite |
| Q3 | What is the actual relationship between self-modification (exo) and verification (Temper) — opposed, or complementary at different layers? | Open. Sharper form after exo: are they opposed, or is one *prevention* and the other *recovery*, which are complements? **Hold open a third reading before the concept document commits:** Temper's L2 is fault-injected deterministic simulation, which is prevention-style machinery aimed at behaviour under failure. If it proves *recovery* properties by prevention-style methods, then prevention/recovery is a **property** axis and formal/empirical is a **method** axis, and the two are independent rather than two ends of one line |
| Q4 | Which of the four verification rigor levels does each harness actually implement? | exo: observability partial (instrumented well, but the agent closes the loop, not the harness); the other three absent, and the shadow-evaluation gap is one the project names itself |
| Q5 | **New.** When a project's documentation states a safety property in structural language that another of its own documents qualifies as a configuration default, which does the record report? | Raised by exo. Current answer: both, held against each other, without inflating the discrepancy into a scandal |
