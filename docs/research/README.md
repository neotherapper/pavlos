# Research Records

One record per harness. Format and rules: [`../../DESIGN.md`](../../DESIGN.md) §4–§5.

## Target list

Existence and descriptions verified 2026-08-16 by reading each repository directly. **No research
records written yet** — the descriptions below are one-line orientation, not findings.

### Named targets

| Harness | Language | One line | Axis (hypothesis) | Status |
|---|---|---|---|---|
| **pi** | ? | Named by the owner; needs identification before research — several projects use this name | ? | `not-started` |
| **OpenClaw** | ? | Self-hosted always-on personal agent running inside chat apps | ? | `not-started` |
| **exo** (`exoharness/exo`) | Rust + TypeScript | *"an agent + harness architecture that is fully recursive, able to safely edit all aspects of itself at runtime"* — sandboxed Ubuntu, snapshots/rollback, canonical state stored outside the sandbox to prevent recursive loops | A? | `not-started` |
| **DeepSeek Harness** (`dsh`) | TypeScript | *"Everything is a Plugin"* — plugin architecture on Cordis, spatiotemporal composability. **Developer preview; breaking changes expected** | ? | `not-started` |
| **Temper** (`nerdsane/temper`) | Rust | Verified operating layer for agents; specs verified by an SMT → model-checking → simulation → property-testing cascade before deployment. **0.1.0 pre-release** | **A** | `not-started` |
| **RLM** (`alexzhang13/rlm`) | Python | Recursive Language Models — context and prompts as objects in a code environment; the model issues sub-calls to itself as executable code rather than JSON tool calls | neither | `not-started` |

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

Depth over coverage. Suggested first three, and why:

1. **exo** — the most extreme position on self-modification. If a harness can safely rewrite its own
   policies at runtime, the question of what a harness *is* gets sharper.
2. **Temper** — the opposite extreme: capabilities must be *proved* before they run. exo and Temper
   bracket the design space.
3. **RLM** — sidesteps the tool-calling frame entirely. Useful precisely because it does not fit the
   others' shape.

Then DeepSeek Harness for the plugin-composability angle, and OpenClaw for the always-on personal
runtime case.

## Open questions for the lab

| # | Question |
|---|---|
| Q1 | Which harnesses address Axis B (factual truth) at all, versus assuming the model handles it? |
| Q2 | Is "harness" one thing, or several unrelated things sharing a word? The twelve categories suggest the latter |
| Q3 | What is the actual relationship between self-modification (exo) and verification (Temper) — opposed, or complementary at different layers? |
| Q4 | Which of the four verification rigor levels — deterministic simulation, formal specification, shadow evaluation, observability feedback — does each harness actually implement? |
