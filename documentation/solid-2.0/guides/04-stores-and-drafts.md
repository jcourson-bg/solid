# Stores and the Draft-First Model

> In Solid v2, updating a store feels like editing a regular JavaScript object — because it basically is.

## The v1 way: path arguments

In Solid v1, updating nested store values meant passing a "path" of keys and values to the setter:

```js
const [store, setStore] = createStore({
  user: {
    address: {
      city: "London"
    }
  }
});

// Update a nested value
setStore("user", "address", "city", "Paris");
```

This worked, but it was unique syntax that didn't look like anything else in JavaScript. For complex updates — pushing to an array, updating multiple fields, conditionally setting values — you needed `produce`:

```js
import { produce } from "solid-js/store";

setStore(produce(draft => {
  draft.user.address.city = "Paris";
  draft.user.address.zip = "75001";
  draft.todos.push({ text: "Pack bags" });
}));
```

## The v2 way: draft-first by default

In v2, `produce`-style drafts are the **default**. Just pass a function to the setter and mutate the draft:

```js
const [store, setStore] = createStore({
  user: {
    address: { city: "London" }
  },
  todos: []
});

// Just... write to it
setStore(s => {
  s.user.address.city = "Paris";
  s.user.address.zip = "75001";
  s.todos.push({ text: "Pack bags" });
});
```

No import. No wrapping. Just a function that receives a mutable draft and modifies it. Under the hood, Solid is still doing fine-grained reactive updates — only the specific properties you touched will notify their subscribers.

---

## How to think about it: the "scratch copy" model

When you call `setStore(fn)`, imagine:

1. The system gives you a **scratch copy** (draft) of the store
2. You make whatever changes you want to that copy
3. When your function returns, the system looks at what you changed and applies *only those changes* reactively

```
setStore(s => {           ← You get a scratch copy
  s.name = "Alice";       ← Scribble on it
  s.items.push("new");    ← Scribble some more
});                        ← System diffs and applies changes
```

The result: only the things you actually touched trigger updates. If you changed `s.name` but not `s.age`, components reading `store.age` don't re-render.

---

## Replacing values: return from the callback

If you want to wholesale-replace the store contents (rather than mutate), return a new object:

```js
// Mutate (default): only changed fields update
setStore(s => {
  s.count = 0;
});

// Replace (return a value): shallow diff against the new object
setStore(s => {
  return { ...s, count: 0, items: [] };
});
```

The difference is subtle but matters: returning a value tells Solid "here's the whole new shape" and it does a shallow reconciliation. Mutating says "I'm making surgical edits."

---

## `storePath`: if you miss the old syntax

If your team is migrating from v1 and the path-style setters were a big part of your codebase, `storePath` is an opt-in compatibility helper:

```js
import { storePath } from "solid-js";

// These do the same thing:
setStore(s => { s.user.address.city = "Paris"; });
setStore(storePath("user", "address", "city", "Paris"));
```

`storePath` also supports the advanced patterns from v1:

```js
// Range update
setStore(storePath("items", { from: 1, to: 4, by: 2 }, 99));

// Delete a property
setStore(storePath("nickname", storePath.DELETE));
```

But for new code, the draft style is simpler and more familiar.

---

## New helpers: `merge`, `omit`, `snapshot`, `deep`

### `merge` (replaces `mergeProps`)

Merges objects together. One key behavioral change: **`undefined` is a real value** that overrides, not a "skip":

```js
// v1: mergeProps — undefined means "use default"
const merged = mergeProps({ color: "blue" }, { color: undefined });
// merged.color === "blue" (undefined was ignored)

// v2: merge — undefined is a real value
const merged = merge({ color: "blue" }, { color: undefined });
// merged.color === undefined (explicitly overridden!)
```

This is more predictable — what you see is what you get.

### `omit` (replaces `splitProps`)

Instead of splitting props into two groups (which requires naming both sides), just say what you don't want:

```js
// v1: splitProps
const [local, rest] = splitProps(props, ["class", "style"]);
// You had to handle both local and rest

// v2: omit
const rest = omit(props, "class", "style");
// Just use props.class / props.style directly, and rest for everything else
```

### `snapshot` (replaces `unwrap`)

When you need a plain, non-reactive JavaScript object (for serialization, logging, or passing to a library that doesn't understand Solid stores):

```js
const plain = snapshot(store);
JSON.stringify(plain); // works!
localStorage.setItem("state", JSON.stringify(plain));
```

### `deep` — observe everything

Normally, store tracking is property-level: reading `store.name` only tracks `name`, not `store.items` or anything else. When you need to react to *any* change in a store (like for auto-save or logging), use `deep`:

```js
createEffect(
  () => deep(store),
  (snapshot) => {
    console.log("Something changed:", snapshot);
    saveToServer(snapshot);
  }
);
```

**Use this sparingly.** The whole point of stores is fine-grained tracking. `deep` opts out of that. It's useful for auto-save, devtools, and debugging — not for driving UI updates.

---

## Derived stores: `createStore(fn)`

Just like `createSignal(fn)` creates a derived signal, `createStore(fn)` creates a **derived store** — a store whose value is computed from other reactive values:

```js
// A store that always reflects the server's todo list
const [todos] = createStore(() => api.getTodos(), []);

// A store that derives a summary from another store
const [summary] = createStore(
  draft => {
    draft.total = todos.length;
    draft.completed = todos.filter(t => t.done).length;
  },
  { total: 0, completed: 0 }
);
```

The function receives a mutable draft and can read reactive values. When those values change, the function re-runs and the store updates — with fine-grained tracking for each property.

### `createProjection`: the generalized version

For more advanced patterns — like efficiently tracking which item in a list is "selected" without notifying every row — there's `createProjection`:

```js
const [selectedId, setSelectedId] = createSignal("row-1");

// Only the newly-selected and previously-selected keys update
const selected = createProjection((draft) => {
  const id = selectedId();
  draft[id] = true;
  if (draft._prev != null) delete draft[draft._prev];
  draft._prev = id;
}, {});

// In a list:
<For each={rows()}>
  {(row) => <Row highlighted={selected[row().id]} />}
</For>
```

Only two rows re-render when the selection changes (the old one and the new one), not the entire list. This is the replacement for v1's `createSelector`, but more flexible.

---

## The cheat sheet

| Task | v1 | v2 |
|---|---|---|
| Update nested value | `setStore("a", "b", "c", val)` | `setStore(s => { s.a.b.c = val })` |
| Push to array | `setStore("items", items.length, item)` or `produce` | `setStore(s => { s.items.push(item) })` |
| Update multiple fields | `produce(s => { s.a = 1; s.b = 2; })` | `setStore(s => { s.a = 1; s.b = 2; })` |
| Replace whole store | `setStore(reconcile(newData))` | `setStore(() => newData)` |
| Get plain object | `unwrap(store)` | `snapshot(store)` |
| Merge props | `mergeProps(a, b)` | `merge(a, b)` |
| Omit keys | `splitProps(props, ["a"])[1]` | `omit(props, "a")` |
| Derived store | N/A (manual) | `createStore(fn, initial)` |
| Efficient selection | `createSelector(source)` | `createProjection(fn, initial)` |

Next: [The Action Pattern](05-the-action-pattern.md) — how mutations, optimistic UI, and server writes come together.
