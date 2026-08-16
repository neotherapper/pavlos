---
adr: 0001
title: Provenance is a required field, not a convention
status: accepted
date: 2026-08-16
---

# ADR-0001 — Provenance is a required field, not a convention

## Status

Accepted. **Superseded in scope, not in reasoning** — pavlos no longer writes research records; that
practice moved to [zygos](https://github.com/neotherapper/zygos) along with the record format. This
ADR is kept because it originates the discipline both repositories work under, and because zygos's
own ADR-0001 — *a guard checks presence and shape, never truth* — is the direct continuation of the
"known gap" section below.

Rules 1, 3 and 4 in [`CLAUDE.md`](../../CLAUDE.md) carry the reasoning forward for design documents.

## Context

This lab is maintained largely by AI agents, writing research records that a human will later act
on. The specific risk is not that a record is empty — it is that a record is **confidently wrong in
a way that reads as obviously right**.

Three failure modes, observed rather than hypothesised, during the session that bootstrapped this
repo:

1. **A precise figure with no source.** A benchmark result stated to one decimal place, summarised
   from a second-hand file, with no URL. Omitting the URL read as cautious. It was the opposite: the
   claim became unfalsifiable while the precision continued to read as verification.
2. **A plausible name doing the reasoning.** A configuration field described as a restriction
   because it was *named* like one. The documentation said the opposite. Nothing catches this except
   reading the source asking "is this backwards?" — not a freshness check, not a completeness check.
3. **A withdrawn credential presented as current.** Verified months earlier, retired since, with
   third-party sources still describing it as live. A verification *date* does not surface a thing
   that has been withdrawn.

A convention — "cite your sources" — addresses none of these reliably, because it is advice that a
writer under time pressure can satisfy in appearance.

## Decision

Three orthogonal fields are **required** in every research record's frontmatter:

| Field | Answers | Values |
|---|---|---|
| `verified_at` | When did someone look? | ISO date |
| `lifecycle` | Does this still exist? | `current` / `version-changing` / `retired` |
| `provenance` | Are we repeating someone? | `primary` / `secondary` / `relayed` |

None substitutes for another. A record verified in March, from a primary source, describing a
project retired in June, is wrong — and only `lifecycle` catches it.

Additionally: **the "Limits of this record" section is mandatory and non-empty.** A record that
cannot state what it failed to check has not finished.

## Consequences

**Positive**

- Wrong claims become *contestable*. A reader can check a `primary` assertion against the source; an
  unstated assumption cannot be checked mechanically at all.
- Second-hand summarisation stops silently inheriting first-hand authority.
- Aging is surfaced rather than assumed away.

**Negative**

- Every field is **author-asserted**. Nothing prevents writing `primary` on a link never opened.
  These fields make claims explicit and reviewable, not true. The property gained is
  contestability, not correctness, and overselling that distinction would be a worse failure than
  having no fields at all.
- More friction per record. Accepted deliberately: fewer, better-sourced records are the goal.

**Known gap**

These fields track **accuracy**. They are silent on **disclosability** — a perfectly sourced,
correctly attributed quotation of a confidential source passes all three. Worse, `provenance:
primary` is *anti-correlated* with safety there: it certifies first-hand reading, which is exactly
the condition that creates disclosure risk.

Accuracy and disclosability are orthogonal axes. This ADR addresses only the first. The second is
handled structurally instead — see `DESIGN.md` §6, and the decision to make this repository public
so that client material cannot land here without being obviously out of place.

## Alternatives considered

- **A convention in CONTRIBUTING.** Rejected: advice an author can satisfy in appearance is the
  failure mode, not the fix.
- **A single `verified: true/false` flag.** Rejected: collapses three orthogonal questions into one,
  and would have missed all three observed failures.
- **Automated link-checking only.** Rejected: confirms a URL resolves, not that it says what the
  record claims. Failure mode 2 passes a link check trivially.
