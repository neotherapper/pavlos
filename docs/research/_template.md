---
name: <slug>
title: "<Display Name>"
url: <durable project page>
artifact_url: <specific file retrieved, if any>
language: <language(s)>
status: <the project's own stated maturity>
lifecycle: current            # current | version-changing | retired
provenance: primary           # primary | secondary | relayed
verified_at: <YYYY-MM-DD>
axis: []                      # A (structural) | B (factual) | both | neither
primitives: []                # e.g. state-machine, plugin, sandbox, event-log, capability
---

# <Title>

## What it is

One paragraph. Quote the project's own tagline verbatim where it has one — a project's
self-description is evidence about its intent, and paraphrase loses that.

## The problem it solves

What is broken without it. Be concrete about the failure, not the feature.

## Architecture

Components and how they relate. A diagram only if it shows a mechanism the prose cannot.

## Primitives

The units a user of this harness actually manipulates. This is usually the most transferable part
of a record — the vocabulary a design commits to constrains everything built on it.

| Primitive | What it is | Why it matters |
|---|---|---|

## Verification strategy

How does this harness know the agent did the right thing? Map onto the four rigor levels where it
applies:

| Method | Present? | Notes |
|---|---|---|
| Observability-driven feedback | | |
| Shadow evaluation | | |
| Deterministic simulation testing | | |
| Formal specification | | |

If none apply, say so plainly. "Trusts the model" is a finding.

## Which axis

- **Axis A (structural soundness)** — can the system enter a broken state?
- **Axis B (factual truth)** — is the claim about the world correct?

Most harnesses address one and are silent on the other. Which, and does the design acknowledge the
gap or appear unaware of it?

## Tradeoffs

What this design buys, and what it pays. Every architecture commits to something; name it.

## What to steal

Transferable technique, stated so it survives without the source project.

## What not to

Where adopting this would be a mistake, and for whom.

## Limits of this record

**Mandatory, non-empty.** What was not checked, what could not be verified, what a deeper pass would
cover. A record that cannot state its own gaps is not finished.

## Sources

| Source | Type | Retrieved |
|---|---|---|
