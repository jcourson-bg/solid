# Solid v2 — Concept Guides

These guides are designed to build **intuition** about Solid v2's new ideas. They use analogies, progressive examples, and "why does this exist?" explanations rather than listing API changes. Read them in order — each one builds on the last.

## The Guides

### [1. How Reactivity Works Now](01-how-reactivity-works-now.md)
The biggest invisible change: setters don't update reads immediately anymore. Everything is batched. Learn the "mailbox" mental model and when (rarely) to use `flush()`.

### [2. Thinking in Split Effects](02-thinking-in-split-effects.md)
Effects now have two phases: compute (what do I depend on?) and apply (what do I do about it?). Learn the "restaurant kitchen" model and the decision tree for what goes where.

### [3. Async Without createResource](03-async-without-create-resource.md)
The biggest paradigm shift: there's no special async primitive anymore. A memo can return a Promise, and `<Loading>` handles the rest. Learn the difference between initial load and revalidation.

### [4. Stores and the Draft-First Model](04-stores-and-drafts.md)
Store updates now feel like editing a regular JavaScript object. Learn the "scratch copy" model, the new helpers (`merge`, `omit`, `snapshot`, `deep`), and derived stores.

### [5. The Action Pattern](05-the-action-pattern.md)
Mutations follow a three-step recipe: optimistic write, server call, refresh. Learn how `action()`, `createOptimistic`, and `refresh()` work together to build snappy UIs.

### [6. Internals Worth Knowing](06-internals-worth-knowing.md)
18 things you'd only learn by reading the source code — but that change how you think about your Solid code. Covers the O(1) subscription system, the STALE/PENDING state machine, how stores lazily create signals, why `<Match>` is a no-op, how transitions are software transactional memory, and more.

## Also available

- **[LEARNING_GUIDE.md](../LEARNING_GUIDE.md)** — Comprehensive reference with side-by-side v1→v2 code for every change
- **[MIGRATION.md](../MIGRATION.md)** — Quick migration checklist
- **RFCs 01–07** — Detailed design specs for each subsystem
