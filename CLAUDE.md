# CLAUDE.md — operating rules for pavlos

Read [`DESIGN.md`](DESIGN.md) first. It is the specification; this file is the working procedure.

## What this repo is

An **AI agent harness** — the runtime layer that turns a model into an agent. Currently in design;
no implementation yet, deliberately.

The research that shapes it lives in **[zygos](https://github.com/neotherapper/zygos)**, a library of
complete harness specifications. Harness records, the record format, and the provenance discipline
belong there — do not write them here. pavlos consumes zygos's findings as requirements.

## The five rules

1. **Read the primary source.** Never cite something you did not open. A repository README, the docs,
   the source itself — not a summary of them, and not recall. Fetch raw and pin to a commit SHA; a
   branch ref changes content silently *and still resolves*, so no link check catches the drift.
2. **Design decisions carry their reasoning and their alternatives.** A decision recorded without the
   options it beat is a decision no one can revisit. See [`docs/adrs/`](docs/adrs/).
3. **State what you did not check.** Every design document names its own gaps. A document that cannot
   state what it failed to verify is not finished.
4. **Omit weak figures rather than sourcing them weakly.** If a number is not load-bearing, leave it
   out. A precise figure with no source reads as verification while being unfalsifiable.
5. **Nothing private, ever.** This repo is public and holds **no domain content of any kind** — not
   client work, not employer material, not a schema, not a threshold, not a corpus figure. Stripping
   names is not enough; distinctive phrasing survives entity-level redaction. Restate findings in
   fresh words rather than editing originals down.

## Rule 5 is structural here, and that is the point

pavlos is a runtime. It carries no domain data, so there is nothing for private material to attach
to. Domain applications live in their own repositories and follow their own domain's sensitivity.

If you find yourself about to write a domain example into this repo, that is the signal that the
thing belongs in an app repository instead.

**This applies to agent output too.** Anything a subagent extracts from local session transcripts,
other projects, or private repositories stays outside this repository — scratchpad only, never
committed, never quoted into a design document.

## Two axes — check every design decision against both

- **Axis A — structural soundness.** Can the system enter a broken state?
- **Axis B — factual truth.** Is the claim about the world correct?

Most harnesses address one and are silent on the other. "Trusts the model" is a legitimate finding
and a common one.

A distinction inside Axis A that is easy to collapse: **recoverability is not soundness.** Guaranteeing
a way back out of a broken state is not preventing entry to one. Both are worth having; they need
different machinery, and both get called safety.

## Verification rigor levels

When anything here claims to verify something, place it:

| Method | Gives | Cost |
|---|---|---|
| Observability-driven feedback | Production contradicts the design → design updates | Lowest |
| Shadow evaluation | Run the new rule against existing labelled data, compare | Low |
| Deterministic simulation testing | Replayable runs with injected faults | Medium |
| Formal specification | Proof no reachable state violates an invariant | Highest |

And separately: does it **gate**, or does it only **report**? A harness can be beautifully
instrumented and enforce nothing.

## ADRs

Decisions about **pavlos itself** — architecture, build strategy, scope. Use the existing ADR as the
shape: Context with concrete observed failures, Decision, Consequences including the negative ones
and the known gaps, Alternatives considered.

## Working style

**Answer first, one decision at a time, short blocks.** Put durable detail in files and give the
path, not the content. Don't stack open questions — ask the one that blocks the next step.
