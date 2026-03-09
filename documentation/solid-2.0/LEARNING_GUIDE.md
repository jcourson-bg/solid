# Solid 2.0 — Learning Guide

> Based on the [v2.0.0-beta.0 release](https://github.com/solidjs/solid/releases/tag/v2.0.0-beta.0) — *"The \<Suspense\> is Over"*

This guide walks through every major change in Solid 2.0, organized from fundamentals to advanced topics. Each section includes **what changed**, **why**, and **side-by-side v1 → v2 examples**. For quick migration steps, see [MIGRATION.md](MIGRATION.md).

---

## Table of Contents

1. [New Import Layout](#1-new-import-layout)
2. [Reactivity & Batching](#2-reactivity--batching)
3. [Effects — The Compute/Apply Split](#3-effects--the-computeapply-split)
4. [Lifecycle — `onSettled` Replaces `onMount`](#4-lifecycle--onsettled-replaces-onmount)
5. [Signals & Derived Primitives](#5-signals--derived-primitives)
6. [Ownership & Context](#6-ownership--context)
7. [Stores — Draft-First & New Helpers](#7-stores--draft-first--new-helpers)
8. [Control Flow — Unified `For`, `Loading`, `Errored`](#8-control-flow--unified-for-loading-errored)
9. [Async as First-Class — No More `createResource`](#9-async-as-first-class--no-more-createresource)
10. [Actions & Optimistic Updates](#10-actions--optimistic-updates)
11. [DOM — Attributes, Class, Refs](#11-dom--attributes-class-refs)
12. [Dev Guardrails](#12-dev-guardrails)
13. [Complete Rename / Removal Map](#13-complete-rename--removal-map)

---

## 1. New Import Layout

Solid 2.0 restructures where things come from. The DOM runtime and secondary packages are now under `@solidjs/*` scoped packages, and stores are promoted into the core `solid-js` package.

```ts
// ─── DOM runtime ───
// v1
import { render, hydrate } from "solid-js/web";
// v2
import { render, hydrate } from "@solidjs/web";

// ─── Stores (now part of core) ───
// v1
import { createStore } from "solid-js/store";
// v2
import { createStore, reconcile, snapshot, storePath } from "solid-js";

// ─── Hyperscript ───
// v1
import h from "solid-js/h";
// v2
import h from "@solidjs/h";

// ─── Tagged template HTML ───
// v1
import html from "solid-js/html";
// v2
import html from "@solidjs/html";

// ─── Custom renderers ───
// v1
import { createRenderer } from "solid-js/universal";
// v2
import { createRenderer } from "@solidjs/universal";
```

**Why?** Cleaner separation between the reactive core (`solid-js`) and platform-specific runtimes. Stores are used so universally they belong in core.

---

## 2. Reactivity & Batching

### Microtask batching by default

The biggest behavioral change: **setters no longer update reads immediately**. Updates are batched and flushed on the next microtask (or explicitly via `flush()`).

```js
const [count, setCount] = createSignal(0);

setCount(1);
count();   // still 0 — the batch hasn't flushed

flush();
count();   // now 1
```

### `batch` is removed — use `flush`

In v1, you wrapped multiple writes in `batch()` for performance. In v2, *everything* is already batched. If you need synchronous settling (rare), call `flush()`:

```js
// v1
batch(() => {
  setA(1);
  setB(2);
});

// v2 — already batched, no wrapper needed
setA(1);
setB(2);

// When you truly need DOM to reflect changes NOW:
function handleSubmit() {
  setSubmitted(true);
  flush();
  inputRef.focus(); // DOM is up to date
}
```

**Why?** Aligns with Vue/Svelte. Simplifies the model — you never need to think about wrapping writes. `flush()` is the rare escape hatch.

---

## 3. Effects — The Compute/Apply Split

### Two-phase effects

`createEffect` now takes **two functions**: a *compute* phase (tracks dependencies, returns a value) and an *apply* phase (receives the value, performs side effects, can return cleanup).

```js
// ─── v1: single function ───
createEffect(() => {
  el().title = name();
});

// ─── v2: compute → apply ───
createEffect(
  () => name(),                // compute: reactive reads only
  (value) => {                 // apply: side effects, runs after flush
    el().title = value;
  }
);
```

### Cleanup via return value

Instead of `onCleanup` inside effects, return a cleanup function from the apply phase:

```js
// ─── v1 ───
createEffect(() => {
  const id = setInterval(() => console.log(name()), 1000);
  onCleanup(() => clearInterval(id));
});

// ─── v2 ───
createEffect(
  () => name(),
  (value) => {
    const id = setInterval(() => console.log(value), 1000);
    return () => clearInterval(id);  // cleanup
  }
);
```

### Effect with initial value

```js
createEffect(
  () => [a(), b()],        // compute
  (deps) => { /* ... */ },  // apply
  undefined                 // initial value
);
```

### Why split?

Running all compute phases before any apply phases gives the system a clear dependency picture *before* side effects run. This is required for async, `Loading` boundaries, and the new error handling model.

---

## 4. Lifecycle — `onSettled` Replaces `onMount`

`onMount` is removed. Its replacement, `onSettled`, runs when the current activity is settled (after mount, or when the reactive graph is idle). It can also **return cleanup**.

```js
// ─── v1 ───
onMount(() => {
  measureLayout();
});

// ─── v2 ───
onSettled(() => {
  measureLayout();
  const onResize = () => measureLayout();
  window.addEventListener("resize", onResize);
  return () => window.removeEventListener("resize", onResize);
});
```

**Key differences from `onMount`:**
- Can return a cleanup function
- Cannot create nested reactive primitives (breaking change from v1)
- Reactive reads are allowed inside it

### `onCleanup` still exists

`onCleanup` remains for cleanup inside reactive computations (memos, etc.), but is not expected inside side effects — use return-based cleanup instead.

---

## 5. Signals & Derived Primitives

### Function-form `createSignal` — "writable memo"

Pass a function to `createSignal` to create a **derived signal** that can also be written to:

```js
const [count, setCount] = createSignal(0);

// Derived signal — recomputes when count changes
const [doubled] = createSignal(() => count() * 2);

doubled(); // 0
setCount(5);
flush();
doubled(); // 10
```

This replaces many `createComputed` "write-back" patterns.

### `createComputed` is removed

| v1 Pattern | v2 Replacement |
|---|---|
| `createComputed` for write-back | Function-form `createSignal` |
| `createComputed` for derived state | `createMemo` |
| `createComputed` for side effects | Split `createEffect` |

### `createMemo` for readonly derived values (unchanged)

```js
const doubled = createMemo(() => count() * 2);
```

---

## 6. Ownership & Context

### Roots are owned by default

In v2, a `createRoot` inside an owned scope is itself owned by the parent — it will be disposed when the parent is disposed.

```js
function Widget() {
  createRoot((dispose) => {
    const [count, setCount] = createSignal(0);
    onCleanup(() => clearInterval(id));
  });
  // When Widget is disposed, the nested root is too.
}
```

### Detaching is explicit

To create a truly global/detached root, use `runWithOwner(null, ...)`:

```js
export const singleton = runWithOwner(null, () => {
  const [value, setValue] = createSignal(0);
  return { value, setValue };
});
```

### Context: no more `.Provider`

The context value itself is the provider component:

```jsx
// ─── v1 ───
const Theme = createContext("light");
<Theme.Provider value="dark">
  <Page />
</Theme.Provider>

// ─── v2 ───
const Theme = createContext("light");
<Theme value="dark">
  <Page />
</Theme>
```

---

## 7. Stores — Draft-First & New Helpers

### Draft-first setters ("produce by default")

Store setters now receive a **mutable draft** — no need for `produce`:

```js
const [store, setStore] = createStore({ greeting: "hi", list: [] });

// ─── v2: draft-first (default) ───
setStore((s) => {
  s.greeting = "hello";
  s.list.push("value");
});
```

Returning a value from the callback performs a shallow replacement/diff:

```js
setStore((s) => {
  return { ...s, list: [] };
});
```

### `storePath` — compatibility helper

For v1-style path setters, use the `storePath` helper:

```js
// v2 preferred: draft-first
setStore((s) => {
  s.user.address.city = "Paris";
});

// v1-style compat via storePath
setStore(storePath("user", "address", "city", "Paris"));

// Patterns: indices, filters, ranges, delete
setStore(storePath("items", { from: 1, to: 4, by: 2 }, 99));
setStore(storePath("nickname", storePath.DELETE));
```

### Derived stores: `createStore(fn)` and `createProjection`

Function-form `createStore` creates a **derived store**:

```js
const [items] = createStore(() => api.listItems(), []);

const [cache] = createStore(
  (draft) => {
    draft.total = items().length;
  },
  { total: 0 }
);
```

`createProjection` is a more general tool for derived stores with reconciliation:

```js
const [selectedId, setSelectedId] = createSignal("a");

const selected = createProjection((s) => {
  const id = selectedId();
  s[id] = true;
  if (s._prev != null) delete s[s._prev];
  s._prev = id;
}, {});
```

### Renamed helpers

| v1 | v2 | Notes |
|---|---|---|
| `mergeProps(a, b)` | `merge(a, b)` | `undefined` now overrides (is a real value) |
| `splitProps(props, ["a"])` | `omit(props, "a")` | Returns view without listed keys |
| `unwrap(store)` | `snapshot(store)` | Returns non-reactive plain value |

### `deep(store)` for full observation

```js
createEffect(
  () => deep(store),
  (snapshot) => {
    // runs when ANYTHING inside store changes
  }
);
```

---

## 8. Control Flow — Unified `For`, `Loading`, `Errored`

### `Index` is gone — use `<For keyed={false}>`

`For` now handles both keyed (default) and non-keyed iteration. Children always receive **accessors**:

```jsx
// ─── v1: Index ───
<Index each={items()}>
  {(item, i) => <Row item={item()} index={i} />}
</Index>

// ─── v2: For with keyed={false} ───
<For each={items()} keyed={false}>
  {(item, i) => <Row item={item()} index={i()} />}
</For>
```

All `For` forms:

```jsx
// Default keyed (by identity)
<For each={todos()}>
  {(todo, i) => <TodoRow todo={todo()} index={i()} />}
</For>

// Non-keyed (by index, like old Index)
<For each={todos()} keyed={false}>
  {(todo, i) => <TodoRow todo={todo()} index={i()} />}
</For>

// Custom key function
<For each={todos()} keyed={(t) => t.id}>
  {(todo) => <TodoRow todo={todo()} />}
</For>

// Fallback
<For each={todos()} fallback={<EmptyState />}>
  {(todo) => <TodoRow todo={todo()} />}
</For>
```

### New: `<Repeat>` for count-based rendering

No list diffing — great for skeletons, numeric ranges, windowed UIs:

```jsx
<Repeat count={10}>{(i) => <Skeleton index={i} />}</Repeat>

<Repeat count={visibleCount()} from={start()}>
  {(i) => <Row index={i} />}
</Repeat>
```

### `Suspense` → `Loading`

```jsx
// ─── v1 ───
<Suspense fallback={<Spinner />}>
  <Profile />
</Suspense>

// ─── v2 ───
<Loading fallback={<Spinner />}>
  <Profile />
</Loading>
```

`Loading` handles **initial readiness** — the first time a subtree reads async values that aren't ready. Once the UI has been produced, subsequent revalidation does *not* tear it down (use `isPending` for that).

### `ErrorBoundary` → `Errored`

```jsx
// ─── v1 ───
<ErrorBoundary fallback={(err, reset) => <ErrUI err={err} reset={reset} />}>
  <Page />
</ErrorBoundary>

// ─── v2 ───
<Errored fallback={(err, reset) => <ErrUI err={err} reset={reset} />}>
  <Page />
</Errored>
```

### `Show` and `Switch`/`Match` — mostly unchanged

Function children receive accessors (call them!):

```jsx
<Show when={user()} fallback={<Login />}>
  {(u) => <Profile user={u()} />}
</Show>

<Switch fallback={<NotFound />}>
  <Match when={route() === "home"}><Home /></Match>
  <Match when={route() === "profile"}><Profile /></Match>
</Switch>
```

---

## 9. Async as First-Class — No More `createResource`

### The big idea

Any computation can return a Promise (or AsyncIterable). Consumers read the accessor normally; if it's not ready, the reactive graph **suspends** and `<Loading>` shows a fallback.

```js
// ─── v1 ───
const [user] = createResource(id, fetchUser);

// ─── v2 ───
const user = createMemo(() => fetchUser(id()));
```

```jsx
<Loading fallback={<Spinner />}>
  <Profile user={user()} />
</Loading>
```

**No more `createResource`.** Async is just part of computations.

### `isPending(fn)` — stale-while-revalidating

`isPending` tells you "this expression has pending async work but also has a usable stale value." It is **false during the initial `Loading` fallback** (no stale value exists yet).

```jsx
const users = createMemo(() => fetchUsers());
const listPending = () => isPending(() => users());

<>
  <Show when={listPending()}>{/* subtle "refreshing…" indicator */}</Show>
  <Loading fallback={<Spinner />}>
    <UserList users={users()} />
  </Loading>
</>
```

### `latest(fn)` — peek at in-flight values

Read the "in-flight" value of a signal/computation during transitions:

```js
const [userId, setUserId] = createSignal(1);
const user = createMemo(() => fetchUser(userId()));

const latestUserId = () => latest(userId);
```

### `refresh()` — explicit recomputation

After a server write, force recomputation of derived reads:

```js
const [todos] = createStore(() => api.getTodos(), []);

const addTodo = action(function* (todo) {
  yield api.addTodo(todo);
  refresh(todos);             // recompute derived reads
});
```

### Transitions are built-in

`startTransition` and `useTransition` are **removed**. Transitions are a core scheduling concept now — multiple can be in flight. Use `isPending` and `Loading` for the UI side.

---

## 10. Actions & Optimistic Updates

### `action(fn)` — structured async mutations

`action()` wraps a generator (or async generator) that coordinates optimistic writes, async work, and refreshes:

```js
const [todos, setOptimisticTodos] = createOptimisticStore(() => api.getTodos(), []);

const addTodo = action(function* (todo) {
  // 1. Optimistic UI
  setOptimisticTodos((todos) => { todos.push(todo); });

  // 2. Server write
  yield api.addTodo(todo);

  // 3. Refresh reads
  refresh(todos);
});
```

### `createOptimistic` — optimistic signal

Like `createSignal`, but writes are treated as optimistic — they revert when the transition completes:

```js
const [name, setName] = createOptimistic("Alice");

const updateName = action(function* (next) {
  setName(next);              // optimistic
  yield api.saveName(next);   // server
});
```

### `createOptimisticStore` — optimistic store

The store version, commonly derived from a source:

```js
const [todos, setOptimisticTodos] = createOptimisticStore(() => api.getTodos(), []);

const addTodo = action(function* (todo) {
  setOptimisticTodos((todos) => { todos.push(todo); });
  yield api.addTodo(todo);
  refresh(todos);
});
```

---

## 11. DOM — Attributes, Class, Refs

### Attributes over properties

v2 favors **HTML attributes** (lowercase) over DOM properties. This simplifies SSR and web component interop:

```jsx
<video muted={true} />   // adds attribute
<video muted={false} />  // removes attribute
```

### `attr:`, `bool:`, `oncapture:` removed

These namespaces are no longer needed with the unified attribute model.

### `classList` merged into `class`

`class` now accepts strings, objects, and arrays (clsx-style):

```jsx
// ─── v1 ───
<div class="card" classList={{ active: isActive(), disabled: isDisabled() }} />

// ─── v2 ───
<div class={["card", { active: isActive(), disabled: isDisabled() }]} />
```

All forms:

```jsx
<div class="card" />
<div class={{ active: isActive(), disabled: isDisabled() }} />
<div class={["card", props.class, { active: isActive() }]} />
```

### `use:` directives → `ref` directive factories

The `use:` namespace is removed. Directives are now `ref` callbacks:

```jsx
// ─── v1 ───
<button use:tooltip={{ content: "Save" }} />

// ─── v2 ───
<button ref={tooltip({ content: "Save" })} />
```

Compose multiple directives/refs with arrays:

```jsx
<button ref={[autofocus, tooltip({ content: "Save" })]} />
```

### Two-phase directive factories

The recommended pattern separates owned setup from unowned DOM application:

```js
function titleDirective(source) {
  // Setup phase (owned): create reactive primitives
  let el;
  createEffect(source, (value) => {
    if (el) el.title = value;
  });

  // Apply phase (unowned): receives the element
  return (nextEl) => {
    el = nextEl;
    el.title = source();
  };
}

// Usage:
<button ref={titleDirective(() => props.title)} />
```

---

## 12. Dev Guardrails

Solid 2.0 adds dev-only warnings to catch subtle bugs early.

### "Top-level reactive read" warning

Reading reactive values at the top level of a component body warns:

```jsx
// ❌ warns
function Bad(props) {
  const n = props.count;
  return <div>{n}</div>;
}

// ✅ read inside JSX (tracked) or wrap in untrack
function Good(props) {
  return <div>{props.count}</div>;
}
```

**Also applies to destructuring:**

```jsx
// ❌ warns
function Bad({ title }) {
  return <h1>{title}</h1>;
}

// ✅ keep the props object
function Good(props) {
  return <h1>{props.title}</h1>;
}
```

### "Write inside reactive scope" warning

Writing to signals inside effects/memos warns:

```js
// ❌ warns
createMemo(() => setDoubled(count() * 2));

// ✅ derive instead
const doubled = createMemo(() => count() * 2);
```

When you truly need to write from scope (internal flags), opt in:

```js
const [ref, setRef] = createSignal(null, { pureWrite: true });
```

---

## 13. Complete Rename / Removal Map

| v1 | v2 | Category |
|---|---|---|
| `solid-js/web` | `@solidjs/web` | Imports |
| `solid-js/store` | `solid-js` | Imports |
| `solid-js/h` | `@solidjs/h` | Imports |
| `solid-js/html` | `@solidjs/html` | Imports |
| `solid-js/universal` | `@solidjs/universal` | Imports |
| `batch(fn)` | *removed* — use `flush()` | Reactivity |
| `on(deps, fn)` | *removed* — use split effects | Reactivity |
| `createComputed` | `createMemo`, `createSignal(fn)`, or split `createEffect` | Reactivity |
| `createRenderEffect` | Split form same as `createEffect` | Reactivity |
| `onMount` | `onSettled` | Lifecycle |
| `onError` / `catchError` | Effect `error` callback / `Errored` | Error handling |
| `createResource` | Async `createMemo` / `createStore(fn)` + `Loading` | Async |
| `startTransition` / `useTransition` | *removed* — built-in transitions + `isPending` / `Loading` | Async |
| `Suspense` | `Loading` | Control flow |
| `ErrorBoundary` | `Errored` | Control flow |
| `Index` | `<For keyed={false}>` | Control flow |
| `mergeProps` | `merge` | Helpers |
| `splitProps` | `omit` | Helpers |
| `unwrap` | `snapshot` | Stores |
| `createSelector` | `createProjection` / `createStore(fn)` | Stores |
| `classList` | `class` (object/array forms) | DOM |
| `use:` directives | `ref` directive factories | DOM |
| `attr:` / `bool:` | *removed* — standard attribute behavior | DOM |
| `oncapture:` | *removed* | DOM |
| `Context.Provider` | Context directly as component | Context |

---

## Further Reading

### Concept Guides (start here for intuition)

Narrative guides that build mental models with analogies and progressive examples:

- [How Reactivity Works Now](guides/01-how-reactivity-works-now.md) — the "mailbox" model for batching
- [Thinking in Split Effects](guides/02-thinking-in-split-effects.md) — the "restaurant kitchen" model for compute/apply
- [Async Without createResource](guides/03-async-without-create-resource.md) — the paradigm shift, `Loading` vs `isPending`
- [Stores and the Draft-First Model](guides/04-stores-and-drafts.md) — the "scratch copy" model for store updates
- [The Action Pattern](guides/05-the-action-pattern.md) — optimistic writes, server calls, and refresh
- [Internals Worth Knowing](guides/06-internals-worth-knowing.md) — 18 things from the source code that change how you think about Solid

### RFCs (detailed design specs)

- [01 — Reactivity, batching, and effects](01-reactivity-batching-effects.md)
- [02 — Signals, derived primitives, and ownership](02-signals-derived-ownership.md)
- [03 — Control flow](03-control-flow.md)
- [04 — Stores](04-stores.md)
- [05 — Async data](05-async-data.md)
- [06 — Actions and optimistic updates](06-actions-optimistic.md)
- [07 — DOM](07-dom.md)
- [Migration guide (quick checklist)](MIGRATION.md)
