# pavlos

**A research lab for AI agent harnesses.**

A model answers; an agent acts. The **harness** is the runtime that turns one into the other — and
it is where reliability actually lives. This repository exists to understand that layer deeply:
what has been built, what the designs have in common, where they disagree, and which techniques
survive contact with a domain where being wrong is expensive.

Named after Pavlos.

---

## Why this exists

Three claims, from practitioners building agents in production, converge on one idea:

> **"Prompts are suggestions."** Identify what the agent should always do, and make it a guardrail
> instead. *Pull it out of the prompt and put it in the harness — now the agent doesn't have to
> think about it, and has more context and attention for where it can really thrive.*

> **"You're no longer writing the code; you're shaping the work."** Deciding what the agent should
> see, what tools it should have, what success means, how failure should be detected.

> **"The agent generates, the harness verifies, telemetry validates."** If something is wrong, the
> feedback updates *the harness* — and the agent tries again.

If that is right, then the harness — not the prompt, and not the model — is the thing worth
studying. This repo is the study.

## What's here

| Path | Contents |
|---|---|
| [`DESIGN.md`](DESIGN.md) | How this lab works: research flow, record format, verification rules |
| [`docs/research/`](docs/research/) | One record per harness, plus the target list |
| [`docs/concepts/`](docs/concepts/) | Cross-cutting techniques: verification methods, context engineering, tool design |
| [`docs/adrs/`](docs/adrs/) | Decisions about the lab itself, with rationale |

## The rule that shapes everything

**Every claim carries its provenance.** Not as a convention — as a required field.

```yaml
provenance: primary      # primary | secondary | relayed
verified_at: 2026-08-16
lifecycle: current       # current | version-changing | retired
```

`verified_at` records *when someone looked*. `lifecycle` records *whether the thing still exists*.
`provenance` records *whether we are repeating someone*. They are orthogonal and all three are
needed — a credential verified in March and withdrawn in June is stale in a way a date alone cannot
surface, and a figure quoted confidently from a third-party summary is not the same as one read
from the source.

The failure this prevents is specific: **omitting a source does not make an unverified figure safer
— it makes it unfalsifiable, while the precision still reads as verification.**

## Scope boundary

This repository is **public** and covers **public, open-source harnesses only**.

No client work, no employer-internal material, no private-repo contents — not paths, not schema
internals, not thresholds, not verbatim text. Note that stripping identifying nouns is *not*
sufficient: distinctive phrasing survives entity-level redaction. The boundary here is structural
rather than a discipline to maintain, which is why the repo is public by choice.

## Relationship to the learning path

This lab is the practical half of an AI-engineering learning path organised around two axes:

- **Axis A — structural soundness.** Can the system enter a broken state? State machines, guards,
  invariants, model checking, property testing.
- **Axis B — factual truth.** Is the claim about the world correct? Source attribution, entailment,
  corroboration, contradiction detection.

They are genuinely different problems. A specification can be formally perfect with every fact
inside it fabricated. Harnesses in the wild tend to address one axis well and the other not at all;
noting which is a standing question for every record here.

## Status

Bootstrapped 2026-08-16. Target list assembled and verified.

| Record | Kind | Axis | State |
|---|---|---|---|
| [**exo**](docs/research/harnesses/exo.md) | agent-harness | A, partial — *recoverability, not soundness* | done |
| Temper | — | — | next |
| RLM | — | — | queued |

Unwritten rows are blank on purpose. `kind` and `axis` are derived from the sources *in* a record;
filling them in ahead of one would publish a guess in the position where this repo publishes
findings.

Full target list, conventions in flight and open questions:
[`docs/research/README.md`](docs/research/README.md).
