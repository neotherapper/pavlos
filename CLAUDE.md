# CLAUDE.md — operating rules for pavlos

Read [`DESIGN.md`](DESIGN.md) first. It is the specification; this file is the working procedure.

## What this repo is

A research lab on **AI agent harnesses** — the runtime layer that turns a model into an agent.
Output is sourced markdown research, not code.

## The five rules

1. **Read the primary source.** Never cite something you did not open. A repository README, the
   docs, the source itself — not a summary of them, and not recall.
2. **Every record carries `provenance`, `verified_at`, `lifecycle`.** Required frontmatter, not
   convention. See [`docs/adrs/ADR-0001`](docs/adrs/ADR-0001-provenance-as-required-field.md).
3. **"Limits of this record" is mandatory and non-empty.** State what you did not check. A record
   that cannot name its own gaps is not finished.
4. **Omit weak figures rather than sourcing them weakly.** If a number is not load-bearing, leave it
   out. Star counts and adoption figures are excluded by default.
5. **Nothing private, ever.** This repo is public. No client or employer material — not paths, not
   schema internals, not thresholds, not verbatim text. Stripping names is not enough; distinctive
   phrasing survives it. Restate findings in fresh words rather than editing originals down.

## Writing a research record

```bash
cp docs/research/_template.md docs/research/harnesses/<slug>.md
```

Fill every section. Then update the target-list status in
[`docs/research/README.md`](docs/research/README.md).

**Before marking a record done, ask the three questions that catch real defects:**

- Is any claim here *precise but unsourced*? Precision reads as verification whether or not it is.
- Is any claim here true of the *name* rather than the *thing*? Re-read the source asking "is this
  backwards?"
- Would this still be true if the project changed last month? If unsure, that is `lifecycle`.

## Concept documents

When a technique recurs across three or more harnesses, lift it into `docs/concepts/` and cite each
occurrence. Concepts are the durable output; individual records age.

## ADRs

Decisions about **the lab itself** — format, scope, process. Not about harnesses. Use the existing
ADR as the shape: Context with concrete observed failures, Decision, Consequences including the
negative ones and the known gaps, Alternatives considered.

## Two axes — classify every harness

- **Axis A — structural soundness.** Can the system enter a broken state?
- **Axis B — factual truth.** Is the claim about the world correct?

Most harnesses address one and are silent on the other. Which, and does the design appear aware of
the gap? "Trusts the model" is a legitimate finding, and a common one.

## Verification rigor levels

When a harness verifies anything, place it:

| Method | Gives | Cost |
|---|---|---|
| Observability-driven feedback | Production contradicts the harness → harness updates | Lowest |
| Shadow evaluation | Run the new rule against existing labelled data, compare | Low |
| Deterministic simulation testing | Replayable runs with injected faults | Medium |
| Formal specification | Proof no reachable state violates an invariant | Highest |

## Working style

**Answer first, one decision at a time, short blocks.** Put durable detail in files and give the
path, not the content. Don't stack open questions — ask the one that blocks the next step.
