# pavlos — Design Document

**An AI agent harness**

| | |
|---|---|
| **Owner** | George Pilitsoglou |
| **Repository** | `neotherapper/pavlos` (public) |
| **Document Version** | 2.0 — August 2026 |
| **Status** | Design. No implementation. |

> **Version 1.0 described a research lab.** That work now lives in
> [zygos](https://github.com/neotherapper/zygos), which owns the harness specifications, the record
> format, and the provenance discipline. pavlos is the thing the research was for.

---

## 1. What pavlos is

A runtime that turns a model into an agent, built to be the substrate under several unrelated domain
applications rather than a single-purpose tool.

It is deliberately **not** a daily driver, though one of its apps may be. The distinction matters
because it changes what may be changed casually: a harness with one user can rewrite itself freely,
and a harness several projects depend on cannot.

## 2. Goals and non-goals

### Goals

| # | Goal | Success signal |
|---|---|---|
| G1 | Be a substrate, not a product | Two unrelated domain apps run on it without either forking it |
| G2 | Prevention at the runtime layer | A class of broken state is unreachable, not merely recoverable |
| G3 | Evolvability at the app layer | An agent can rewrite an app's behaviour at runtime without the runtime becoming unsound |
| G4 | Cost as a design property | Prompt-cache reuse holds by construction rather than by discipline |
| G5 | Hold no domain content | The scope boundary is structural — there is nothing here for private material to attach to |

### Non-goals

- **Breadth of integrations.** `best-of-Agent-Harnesses` catalogues 161 projects. Competing on
  surface area is not the plan.
- **Being the agent loop for everyone.** A substrate that tries to own semantics stops being small
  enough to trust. See §4.
- **Domain content.** Not one row of it, in this repository, ever.
- **Ranking or recommending other harnesses.** zygos states tradeoffs; neither repo declares winners.

## 3. Repository topology

```
pavlos ─ the runtime. no domain content, ever.
   │
   ├── zygos      harness specifications — the research library, and the pilot app
   └── (apps)     one repository per domain, each following its own domain's sensitivity
```

The model is Temper → Katagami: a runtime, and a library built on it. Katagami is not Temper's only
app; Crucible is another. That a runtime carries two unrelated domains is the evidence it is a
runtime at all.

**zygos is not privileged.** It is the first app, chosen as the pilot because it is the one where
being wrong is cheapest. The pattern should be proved there before any dependent project is bet on
it.

## 4. The layering decision

The design space is bracketed by two projects taking opposite positions:

- **exo** — an agent that can rewrite every part of itself at runtime, including harness policy. It
  does not prevent the system entering a broken state; it guarantees a path back out.
- **Temper** — a verification cascade proves a specification sound before it deploys.

The tempting reading is that Temper is exo's mirror image: refusing to go in rather than offering a
way back out. **That reading is wrong, and reading the source rather than the summary is what
corrects it.** Temper's hot-swap protocol (`docs/AGENT_GUIDE.md` §12) runs:

```
1. Agent generates new TransitionTable from modified spec
2. Verification cascade runs on new table
3. Shadow test: compare old and new tables on test cases
4. If shadow test passes: SwapController.swap(new_table)
5. If production degrades: automatic rollback
```

Steps 2–3 are prevention. **Step 5 is recovery** — and it sits inside the most
prevention-committed system in the field, at the specification layer rather than the infrastructure
layer.

### The principle that actually follows

Step 5 exists because step 3 runs against *test cases*, and a test suite is finite. Proof covers the
properties you thought to state; shadow testing covers the cases you thought to write.

**Verification is necessarily finite, so a prevention layer needs a recovery backstop sized to its
residual.** Prevention-only is not available at any layer. A design that claims it has either not
looked for the residual or is not describing what it built.

### Graduated, not binary

Temper's three execution tiers are the better model — rigidity varies by *what* is changing, not by
which layer owns it:

| Tier | What changes | Redeploy? |
|---|---|---|
| **Compiled** | Full actor code | Yes |
| **Interpretable** | Transition tables — data | No, hot-swap |
| **Overlay** | Query plans, cache TTLs, placement | No, autonomous optimizer |

So the layering pavlos commits to:

| Layer | Primary | Backstop | Changes |
|---|---|---|---|
| **Runtime** | Prevention | Automatic rollback on post-deploy degradation | Rarely, with proof |
| **Apps** | Recovery | — | Freely, at runtime, by agents |

The argument for putting the boundary here is exo's own: the trusted layer must stay minimal
precisely in order to maximise the space of behaviours that can evolve above it. A trusted layer that
admits one semantic decision drags the rest in behind it and stops being small enough to trust.

**Consequence to hold onto:** the runtime is the part that must not be casually self-modified. That
is a reversal of the instinct that made exo interesting, and it is correct only because pavlos has
dependents and exo does not.

**How this section got fixed, because the process is the point.** The first version of this document
asserted the clean mirror-image split. It was caught by an independent fidelity review in zygos —
one that re-fetches the pinned sources and checks whether non-quoted claims are *backwards*, not
merely whether sections are present. A presence-checking guard would have passed the wrong version
without complaint. That is zygos's ADR-0001 — *a guard checks presence and shape, never truth* —
demonstrated on this document.

## 5. The invariant to build on

Three projects, no shared authors, converge on the same move:

| Project | The claim |
|---|---|
| exo | The agent's entire state is the version of its event log; rewind or fork from any point |
| DeepSeek Harness | Every loop-built request is a pure function of the session log — plugins may not edit a request on its way out, and an invariant check recomputes each request and rejects one carrying an unlogged prefix |
| Temper | The verified specification *is* the runtime execution artifact, which is what keeps proof and implementation aligned |

**The log is the program.** Make that one invariant load-bearing and three things that look like
separate subsystems fall out as consequences of it:

- **Reproducibility** — any past state is reconstructable, so rewind and fork are free
- **Cost** — an append-only prefix is a cacheable prefix, so provider cache reuse holds by
  construction rather than by discipline
- **Provability** — a request that is a pure function of a log is a request you can reason about

That cheap runs and reproducible runs turn out to be the same property is the most useful thing the
research has produced so far. It is also the least verified: it rests on three readings, and the
synthesis is this project's, not the sources'.

## 6. App archetypes

Two shapes account for the intended apps, and they want different things from the runtime:

| Archetype | Shape | Needs most |
|---|---|---|
| **Curated library** | A corpus of researched entries with enforced completeness, published for reading. zygos is one | Guards on presence and shape; publication states; provenance fields; a generated portable export |
| **Decision support** | Judgement over a live, changing corpus, where an answer is acted on | Axis B machinery — source attribution, corroboration, contradiction detection — and an audit trail of why |

The first is well served by what Temper and Katagami already demonstrate. **The second is not served
by anything in the field**, which is the standing finding: harnesses address Axis A and are silent on
Axis B, usually without appearing aware of it.

Instances of both live in separate repositories, some public and some private. None of them live
here, and this document names none of them.

## 7. Open decisions

| # | Decision | State |
|---|---|---|
| D1 | **Build on an existing verified runtime, fork an existing harness, or write from scratch** | **Open — deliberately deferred.** To be answered from filled specification Primitives and Boundaries tables in zygos, not from README impressions. Blocked on 4–5 specs |
| D2 | Plugin-composable or opinionated | Open. Follows D1 |
| D3 | Terminal, web, or both | Open, and less of a fork than it looks: DeepSeek Harness ships both off one core |
| D4 | Sandbox model | Open. Follows D1 |
| D5 | Whether the runtime enforces zygos's record schema, or only checks it | Open. zygos's own ADR-0001 draws the line — a guard can check presence and shape, never truth — which is the shape any answer here has to respect |

**D1 is the one that matters.** The three options differ by roughly a year of work, and the
information needed to choose between them is exactly what zygos is producing.

## 8. Scope boundary

This repository is public and holds no domain content.

| Permitted | Excluded |
|---|---|
| Runtime design and implementation | Any domain data, schema, or corpus |
| Generalised technique from public sources | Client or employer-internal work of any kind |
| The author's own conclusions | Verbatim text from private sources |

The boundary is structural rather than a discipline: a runtime that carries no domain content has
nothing for private material to attach to. Where generalisation is needed, restate the finding in
fresh words — removing names and paths while keeping distinctive phrasing still reproduces
confidential text.

## 9. Summary

A runtime for agents, in design, whose distinguishing commitment is that **prevention belongs at the
substrate and evolvability belongs above it** — on the argument that a harness which can rewrite
itself is safe exactly until something depends on it. Its build strategy is deliberately unanswered
until the research library can answer it from primitives.
