# pavlos — Design Document

**AI Agent Harness Research Lab**

| | |
|---|---|
| **Owner** | George Pilitsoglou |
| **Repository** | `neotherapper/pavlos` (public) |
| **Document Version** | 1.0 — August 2026 |
| **Status** | Active |

---

## 1. Overview

pavlos is a research lab for **AI agent harnesses** — the runtime layer that turns a model into an
agent, together with the layers that layer depends on and the alternatives that replace it. It
produces structured, sourced research records rather than code, and is maintained primarily by AI
agents working under the rules in this document.

The wider clause is deliberate and was added after the first record. The narrow definition —
*the runtime that turns a model into an agent* — excludes targets that plainly belong here. Temper's
own README states it is *"Not the runtime the agent runs in"*; RLM replaces the model call rather
than running a loop around it; exo's own specification defines a harness as the **composite** of a
trusted substrate and a swappable executor. "Harness" denotes several related things sharing a word.
Rather than pick one and lose the others, each record declares which it is — see `kind` in §4.

The lab has two outputs:

1. **Understanding** — a comparative map of the harness ecosystem: architectures, primitives,
   verification strategies, and the tradeoffs each design commits to.
2. **Transferable technique** — the subset of that understanding that can be applied when building
   a harness for a real domain.

It is not a harness itself, and not a framework. It studies them.

## 2. Goals and Non-Goals

### Goals

| # | Goal | Success signal |
|---|---|---|
| G1 | Map the harness ecosystem | A record per harness on the target list, each sourced |
| G2 | Extract cross-cutting technique | Concept documents that cite ≥3 harnesses each |
| G3 | Make provenance structural | Every record carries `provenance`, `verified_at`, `lifecycle`; unsourced claims are visible as such |
| G4 | Stay current | `lifecycle` surfaces withdrawn and version-changing projects rather than silently aging |
| G5 | Feed the learning path | Concept documents map to named learning-track concepts |

### Non-Goals

- Building a harness. This is a study, not an implementation.
- Ranking or recommending. Records state tradeoffs; they do not declare winners.
- Comprehensiveness for its own sake. A shallow record on every project is worth less than a deep
  one on the projects that teach something.
- Any coverage of private or client work. See §6.

## 3. Architecture and Research Flow

The lab is a directory of markdown under version control. There is no application.

| Step | Stage | Description |
|---|---|---|
| 1 | **Target** | A harness is added to the target list in `docs/research/README.md` with `status: not-started` |
| 2 | **Acquire** | Primary sources read directly — repository README, docs, source, published write-ups. Not summaries of them |
| 3 | **Record** | A research record is written against the template, every claim carrying provenance |
| 4 | **Relate** | Findings that recur across harnesses are lifted into `docs/concepts/` |
| 5 | **Decide** | Choices about the lab itself are recorded as ADRs in `docs/adrs/` |
| 6 | **Refresh** | `lifecycle` and `verified_at` drive re-checks; withdrawn projects are marked, not deleted |

```
target list ──► primary sources ──► research record ──┬──► concept document
                                                       │
                                                       └──► ADR (lab decisions)
```

## 4. Record Format

Every research record carries YAML frontmatter:

```yaml
---
name: temper
title: "Temper"
url: https://github.com/nerdsane/temper       # durable page
artifact_url:                                  # specific file retrieved — pin to a commit SHA
commit:                                        # the SHA everything in the record was read at
language: Rust
kind: <derived in the record, not before>      # provisional field — see below
license: MIT / Apache-2.0
status: pre-release                            # the project's own maturity
lifecycle: current                             # current | version-changing | retired
provenance: primary                            # primary | secondary | relayed
verified_at: 2026-08-16
axis: [A]                                      # A structural | B factual | both | neither
primitives: [state-machine, guard, invariant, event-sourcing]
---
```

**`kind` is provisional**, adopted while writing the exo record and not yet ratified by an ADR — held
until three filled records can be cited in one. It exists because the map is worthless if it compares
things that are not comparable. Working values: `agent-harness` (runs the agent loop), `agent-substrate`
(the thing an agent reaches into; does not run the loop), `inference-paradigm` (replaces the model call
itself). Expect this list to grow before it is fixed.

**Pin `artifact_url` to a commit SHA, never a branch ref.** §5 rule 2 exists because object URLs
rotate; a `main` ref is worse than a rotating URL, because its content changes silently *and it still
resolves*, so no link check can detect the drift.

Body sections are fixed so records are comparable: **What it is · Problem it solves · Architecture ·
Primitives · Verification strategy · Which axis · Tradeoffs · What to steal · What not to · Limits
of this record.**

The last section is mandatory and non-empty. A record that cannot state what it failed to check is
not finished.

## 5. Verification and Provenance

Three orthogonal fields, none substitutable for another:

| Field | Answers | Failure it catches |
|---|---|---|
| `verified_at` | When did someone look? | Silent aging |
| `lifecycle` | Does this still exist? | A project withdrawn since it was checked |
| `provenance` | Are we repeating someone? | A relayed claim inheriting first-hand authority |

**All three are author-asserted.** Nothing prevents writing `primary` on a link never opened. They
make a claim explicit and reviewable, not true. The property gained is **contestability**, not
correctness — a wrong `primary` can be caught by a reader, where an unstated assumption cannot be
checked mechanically at all. This limit is stated rather than assumed away.

**Rules:**

1. Read the primary source. Do not cite a source you did not open.
2. Prefer the durable page as `url` and the retrieved file as `artifact_url`. Object URLs rotate.
3. If a figure is not load-bearing, omit it rather than sourcing it weakly.
4. Where a claim cannot be verified, mark it — do not omit the source and keep the precision.
5. Star counts, download counts and adoption figures are excluded by default. They age badly,
   disagree across sources, and rarely change a conclusion.

## 6. Boundaries

This repository is public.

| Permitted | Excluded |
|---|---|
| Public open-source harnesses | Client or employer-internal work |
| Published write-ups and documentation | Private repository contents of any kind |
| Generalised technique | Internal paths, schema details, thresholds, corpus figures |
| The author's own conclusions | Verbatim text from private sources |

**Entity-level redaction is insufficient.** Removing names and paths while keeping distinctive
phrasing still reproduces confidential text. Where generalisation is needed, restate the finding in
fresh words rather than editing the original down.

## 7. Initial Scope

Named targets, verified as existing on 2026-08-16 — see `docs/research/README.md` for the full list
with status.

| Harness | Why it is on the list |
|---|---|
| **pi** | Named by the owner |
| **OpenClaw** | Self-hosted always-on personal agent runtime |
| **exo** | Fully recursive self-editing agent + harness |
| **DeepSeek Harness** | Plugin-composable architecture from a frontier lab |
| **Temper** | Formal verification of agent-authored capabilities |
| **RLM** | Recursive context decomposition as an alternative to tool-calling |
| **best-of-Agent-Harnesses** | Discovery source, not a subject |

## 8. Summary

A markdown research lab, agent-maintained, on the harness layer of AI systems. Its distinguishing
commitment is that **provenance is a required field rather than a convention**, on the argument that
a knowledge base which cannot say where a claim came from will eventually be trusted for one it
should not have been. Its scope boundary is enforced structurally by being public.
