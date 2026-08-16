# pavlos

**An AI agent harness.**

A model answers; an agent acts. The **harness** is the runtime that turns one into the other — and it
is where reliability actually lives. pavlos is an attempt to build one, from what the field has
already got right.

Named after Pavlos.

---

## Status: design, not code

Nothing is built yet, and that is deliberate. The build strategy — whether pavlos is built on an
existing verified runtime, forked from an existing harness, or written from scratch — is **an open
decision, held until the research library has enough filled specifications to answer it from
primitives rather than from README impressions.**

See [`docs/design/`](docs/design/) for what has been decided and what has not.

## The two repositories

| | |
|---|---|
| **pavlos** — this repo | The runtime. Verified, boring, slow to change. Holds **no domain content, ever.** |
| **[zygos](https://github.com/neotherapper/zygos)** | A library of complete AI agent harness specifications, researched and maintained by agents. The research that shapes this one. |

The relationship is [Temper](https://github.com/nerdsane/temper) → [Katagami](https://github.com/arni-labs/katagami): a runtime, and a library
built on it. Katagami is not Temper's only app — Crucible is another — which is the point. A runtime
worth building is one that several unrelated domains can sit on.

## The layering, which is the whole design

The two most interesting harnesses in the field take opposite positions. exo lets an agent rewrite
every part of itself at runtime. Temper refuses to run anything that has not been proved sound first.
They look irreconcilable until you notice they are answering different questions at different layers:

| Layer | Model | Property |
|---|---|---|
| **Runtime** | Temper | **Prevention.** Verified, guarded, boring. Cannot enter a broken state. |
| **Apps** | exo | **Recovery.** Freely evolvable. Rewind, fork, and let agents rewrite them at runtime. |

Self-modification is safe when you are the only thing it can break. It stops being safe the moment
something else depends on the runtime. So evolvability is pushed **up** into the apps and the
substrate stays provable — which is what exo's own specification argues when it says the trusted
layer must stay minimal in order to maximise what can evolve above it.

## Axes every design decision here is checked against

- **Axis A — structural soundness.** Can the system enter a broken state?
- **Axis B — factual truth.** Is the claim about the world correct?

They are genuinely different problems. A specification can be formally perfect with every fact inside
it fabricated. Harnesses in the wild tend to address one well and the other not at all, often without
appearing aware of the gap.

A distinction that falls out of the first axis and is easy to miss: **recoverability is not
soundness, and both get called safety.** A system that guarantees a way back out of a broken state
has not prevented it from entering one. Both are worth having; they need different machinery.

## Scope boundary

This repository is **public**, and holds **no domain content of any kind**.

That is not a discipline to maintain, it is the structure: a runtime that carries no domain data has
nowhere for client or employer material to land, even by accident. Domain apps live in their own
repositories and follow their own domain's sensitivity — some public, some private, none of them
here.

Note that stripping identifying nouns is *not* sufficient for material that does need generalising:
distinctive phrasing survives entity-level redaction. Restate findings in fresh words rather than
editing originals down.

## What's here

| Path | Contents |
|---|---|
| [`DESIGN.md`](DESIGN.md) | What pavlos is, what it is not, and the decisions taken so far |
| [`docs/design/`](docs/design/) | Accumulating requirements, derived from filled specifications in zygos |
| [`docs/adrs/`](docs/adrs/) | Decisions about the project itself, with rationale |
