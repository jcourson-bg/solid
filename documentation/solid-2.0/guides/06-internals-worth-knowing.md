# Internals Worth Knowing

> Things you'd only learn by reading the source — but that will change how you think about your Solid code.

---

## 1. Subscriptions are O(1) to create AND destroy

Most reactive systems use a `Set` or `Map` for subscriptions. Solid uses parallel arrays with cross-referencing slot indices — a bidirectional bipartite graph.

Every signal has `observers[]` and `observerSlots[]`. Every computation has `sources[]` and `sourceSlots[]`. When a computation reads a signal, it appends to both arrays simultaneously and records the *index* in the other's array:

```
Signal A:
  observers:     [Effect1, Effect2]
  observerSlots: [0,       1      ]   ← "Effect1 has me at index 0 in its sources"

Effect1:
  sources:       [Signal A, Signal B]
  sourceSlots:   [0,        2       ]  ← "I'm at index 0 in Signal A's observers"
```

When an effect re-runs and needs to unsubscribe from its old sources, Solid does a **swap-and-pop** — it moves the *last* observer into the vacated slot and patches up the moved observer's `sourceSlots`. No linear search, no `Set.delete()`. This is why Solid's reactive graph scales to thousands of signals without GC pressure.

**What this means for you:** Don't worry about creating lots of signals or fine-grained subscriptions. The bookkeeping overhead is constant per subscription, not per signal count.

---

## 2. There's no topological sort — it walks the owner tree

You might assume that when signals change, Solid sorts computations in dependency order before running them. It doesn't. Instead, `runTop` walks **up the owner tree** (the parent-child creation tree, not the dependency graph), collects dirty ancestors, and processes them top-down.

This works because the owner tree already reflects creation order — parents are always created before children. When Solid finds a dirty ancestor, it evaluates it first, which may cause its children to become clean (if the ancestor's value didn't actually change).

**What this means for you:** The owner tree is not just for cleanup — it's the scheduling backbone. Effects created inside other effects form a natural parent-child relationship that determines execution order. This is one reason nested `createRoot` scoping matters.

---

## 3. STALE vs PENDING: the diamond problem is solved lazily

Signals don't just have "clean" and "dirty" states. There are three states:

```
CLEAN (0)   — nothing changed, I'm good
STALE (1)   — a direct source changed, I definitely need to re-run
PENDING (2) — a grandparent changed, but my direct source (a memo) hasn't
              been evaluated yet, so I MIGHT need to re-run
```

The classic diamond problem:

```
        Signal A
       /        \
    Memo B    Memo C
       \        /
        Effect D
```

When A changes: B and C become STALE (direct dependents). D becomes PENDING (indirect dependent). When it's D's turn, it calls `lookUpstream` which forces B and C to evaluate first. If B's new value equals its old value (because its equality check passes), D might not need to run at all.

**What this means for you:** Memos are not just a convenience — they're **optimization boundaries**. A memo that returns the same value (by `===`) stops propagation. This is why `createMemo(() => items().length)` is powerful: even if `items()` changes reference, if the length is the same, nothing downstream re-runs.

---

## 4. The default equality check is `===`, and that matters more than you think

```js
export const equalFn = (a, b) => a === b;
```

Every signal and memo uses strict reference equality by default:

- Setting a signal to the same primitive → no-op (no notifications)
- Setting a signal to a new object `{}` → always triggers, even if deeply equal
- `{ equals: false }` disables the check entirely — every write notifies

This is why Solid code often looks like:

```js
setItems([...items(), newItem]);
```

...rather than mutating. The new array reference `!==` the old one, so subscribers are notified. But if you accidentally set a signal to the same object reference:

```js
const arr = items();
arr.push(newItem);
setItems(arr); // SAME reference — nothing happens!
```

**What this means for you:** Always create new references for objects/arrays in signals. Or use stores, which handle this for you. If you need a "force update" signal, use `createSignal(undefined, { equals: false })`.

---

## 5. Store signals are created lazily — reading outside tracking is free

When you access `store.name`, the proxy's `get` trap checks if there's a current listener (`getListener()`). If nobody is listening — say, you're reading in an event handler or at the top level — **no signal is created**. The raw value is returned directly with zero overhead.

Signals are only materialized when a property is first read inside a tracking scope (a memo, effect, or JSX expression). This means iterating over a large store object for logging or serialization creates zero reactive infrastructure.

**What this means for you:** Don't be afraid to read stores outside of reactive contexts. There's no hidden cost. The reactivity layer only activates when something is actually tracking.

---

## 6. Stores have TWO signal maps: one for values, one for existence

Every store object has two separate signal dictionaries stored under hidden symbols:

- `$NODE` — fires when a property's **value** changes
- `$HAS` — fires when a property **transitions between existing and not existing**

Changing `store.x` from `1` to `2` fires the `$NODE` signal for `x`, but NOT the `$HAS` signal. Deleting `store.x` fires both. Adding a new property `store.y = 1` fires both for `y`.

This separation prevents false notifications. If you're checking `"name" in store` (the `has` trap), you only care about existence, not value changes. Conversely, reading `store.name` doesn't subscribe you to existence changes of other properties.

**What this means for you:** The `in` operator and property access are tracked independently. This is why `<Show when={"name" in store}>` won't re-render when `store.name` changes from `"Alice"` to `"Bob"` — only when `name` is added or removed.

---

## 7. `produce` uses a completely separate proxy layer

When you call `setStore(produce(fn))` (or in v2, just `setStore(fn)` with draft-first setters), the draft you receive is NOT the store's read proxy. It's a separate write proxy cached in a `WeakMap`:

```
Store read proxy  →  has `get` trap for tracking, no `set` trap
Draft write proxy →  has `get` trap for nesting, `set` trap calls setProperty()
```

Each `set` on the draft proxy calls `setProperty()` directly, which fires the appropriate signals. But because the whole `setStore` call is wrapped in `batch()`, no effects or DOM updates happen until the callback returns.

**What this means for you:** Inside a draft callback, each individual `s.a = 1` is a real reactive write, but they're all batched. You're not building a diff that's applied later — you're making live mutations that are just held back from triggering effects until the batch flushes.

---

## 8. Components are just function calls wrapped in `untrack`

There is no component lifecycle, no component instance, no fiber, no virtual DOM node. `createComponent(MyComponent, props)` is:

```js
untrack(() => MyComponent(props));
```

That's it. The `untrack` wrapper is critical: **the component body itself does not establish reactive dependencies.** Only the memos, effects, and JSX expressions created *inside* the component are tracked. This is why:

- You can't destructure props at the top level (it reads reactively but outside tracking)
- Component functions run once and don't "re-render" — they set up a reactive graph that updates itself
- There's no "component re-render count" to optimize

**What this means for you:** Mental model shift: a component is a factory that runs once and wires up a reactive graph. "Re-rendering" in Solid means individual memos and effects updating — the component function itself never runs again.

---

## 9. JSX is compiled to `template()` + `cloneNode` — not `createElement`

The Babel preset transforms static JSX into `template()` calls that use `innerHTML` to create a template element *once*, then `cloneNode(true)` for each instance:

```jsx
// You write:
<div class="card"><h2>Title</h2></div>

// Compiler produces:
var _tmpl$ = _$template(`<div class="card"><h2>Title</h2></div>`);
const el = _tmpl$(); // cloneNode(true) under the hood
```

Only **dynamic** parts become runtime code. A `<div class={expr}>` gets a separate `effect()` call that targets that specific attribute. Static structures are created by cloning pre-parsed HTML — much faster than building the DOM node-by-node.

**What this means for you:** Static JSX is essentially free. The more static structure you have, the faster initial rendering is. Dynamic expressions are surgical updates on cloned templates, not tree rebuilds.

---

## 10. `<Show when={x}>` uses a truthiness equality check

Non-keyed `<Show>` wraps its condition in a memo with a custom equality function:

```js
(a, b) => !a === !b
```

This means the memo only triggers when the **truthiness** changes, not the value. `<Show when={count()}>` won't re-render children when `count` goes from 1 to 2 — only when it goes from 0 to 1 or vice versa.

Keyed `<Show>` (`<Show when={user()} keyed>`) uses the raw value equality, so children re-create whenever the value's *identity* changes.

**What this means for you:** Non-keyed `<Show>` is cheaper for simple "toggle" patterns. Use `keyed` only when you want children to re-render on *value* changes (like switching between different user objects).

---

## 11. `<Match>` is literally a no-op

```js
export function Match(props) {
  return props;
}
```

`Match` returns its own props object, cast to `JSX.Element`. It renders nothing. `<Switch>` uses `children()` to collect its children, then reads `.when`, `.keyed`, and `.children` directly off those props objects. The `Match` "component" is purely a type-safe data carrier.

**What this means for you:** `<Switch>`/`<Match>` has zero overhead per branch. There's no wrapper element, no component instance, no overhead beyond the condition check.

---

## 12. `mapArray` (the `<For>` engine) handles duplicates with a linked-list trick

When diffing a list, `mapArray` needs to handle the same value appearing multiple times. It builds a `Map<value, firstIndex>` from the new array, plus a `newIndicesNext` array that forms a linked list of duplicate positions:

```
newItems = ["a", "b", "a", "c", "a"]

Map:           "a" → 0,  "b" → 1,  "c" → 3
newIndicesNext: [2,  -1,  4,  -1,  -1]
                 ↑         ↑         ↑
                 "a"@0     "a"@2     "a"@4
                 chains     chains    end
                 to @2      to @4
```

When matching old items, it consumes from the linked list: first `"a"` gets index 0, second `"a"` gets index 2, third gets index 4. No collision, no incorrect reuse.

**What this means for you:** `<For>` correctly handles duplicate values in your list without a `key` prop. Identity (reference equality) is the key. But if you have duplicate *references* (same object at multiple positions), things get subtle — prefer unique references or use `keyed={(item) => item.id}` in v2.

---

## 13. `indexArray` (the old `<Index>`, now `<For keyed={false}>`) does zero diffing

While `mapArray` runs a full diff algorithm, `indexArray` does something far simpler: each position is a stable slot with its own signal. When the array updates:

- Changed positions: just update the signal (`signals[i](newValue)`)
- New positions: create a new `createRoot`
- Removed positions: dispose

No map, no linked list, no common-prefix scan. The value at each index is an **accessor** (a signal), so the mapped output reactively updates without recreating the DOM.

**What this means for you:** Use `<For keyed={false}>` when your data is index-stable (like rows in a table that get updated in-place). It's faster because it skips the diff entirely. Use the default keyed `<For>` when items can move, be inserted, or be removed.

---

## 14. Suspense is a counter, not a special state

Suspense doesn't use a special "suspended" flag. It's a simple increment/decrement counter. When `createResource` (v1) or an async computation (v2) starts loading:

1. It finds the nearest `SuspenseContext` via `useContext`
2. Calls `context.increment()`
3. When the promise resolves, calls `context.decrement()`

When the counter goes from 0 → 1, the fallback shows. When it goes from 1 → 0, the content shows. Multiple async values inside the same boundary just bump the counter higher.

Effects inside a suspended boundary are **buffered in an array** and only flushed to the global effects queue (via `resumeEffects`) when the boundary resolves. This prevents side effects from running on content that isn't visible.

**What this means for you:** Nesting `<Loading>` boundaries is cheap and meaningful. Each boundary has its own counter. An inner boundary can resolve independently of an outer one, giving you progressive loading for free.

---

## 15. Transitions are software transactional memory

This is perhaps the most architecturally interesting part. During a transition, every signal and computation gains *shadow fields*:

- `node.tValue` — the "transition value" (shadow of `node.value`)
- `node.tState` — the "transition state" (shadow of `node.state`)
- `node.tOwned` — children created during the transition

When `Transition.running` is true, reads and writes operate on the `t*` fields. The "real world" (`value`/`state`) is frozen. When the transition completes (all promises resolve), the shadow state is committed atomically:

```js
for (const v of sources) {
  v.value = v.tValue;    // commit shadow → real
  delete v.tValue;        // clean up
}
```

If the transition fails or is superseded, the shadow state is simply discarded — the real values were never touched.

**What this means for you:** Transitions are not "delayed updates" — they're a parallel timeline. The old UI continues showing real values while the transition computes new ones in the shadow. This is why `isPending` can tell you "something is computing in the background" without the UI tearing.

---

## 16. Error handlers are deferred as fake computations

When an error occurs inside a batch (which is most of the time in v2), Solid doesn't run the error handler immediately. Instead, it creates a fake "computation" with just an `fn` field and pushes it onto the `Effects` queue:

```js
Effects.push({
  fn() { runErrors(error, fns, owner); },
  state: STALE
});
```

This prevents error handlers from running mid-transaction where they might read inconsistent state.

**What this means for you:** `<Errored>` boundaries always see a consistent state. You won't get a stale error caught mid-batch while other signals are still updating.

---

## 17. The `runEffects` function is hot-swapped at runtime

Solid starts with a simple effect runner (`runQueue`). The first time `createEffect` is called *anywhere in your app*, it permanently swaps to `runUserEffects` — a two-tier runner that processes render effects before user effects.

If your app only uses `createMemo` and `createSignal` (no effects), it never pays for the user-effect sorting logic.

**What this means for you:** Solid's runtime is pay-for-what-you-use down to the level of individual features. Libraries that only use signals and memos have a smaller runtime footprint.

---

## 18. Hydration IDs use a length-encoding scheme

Server-rendered elements get deterministic IDs like `0a12` — not just concatenated numbers. The encoding is:

```
count=5    → "5"     (1 digit, no prefix)
count=12   → "a12"   (2 digits, prefix 'a')
count=100  → "b100"  (3 digits, prefix 'b')
```

The letter prefix (`String.fromCharCode(96 + digitCount)`) prevents ID collisions. Without it, "child 1, subchild 2" and "child 12" could both produce the string "12". With the encoding, they produce "12" and "a12".

**What this means for you:** If you ever debug hydration mismatches, the element IDs in the DOM follow this pattern. Each component call advances its parent's counter, so the order components render in must match between server and client.

---

## The takeaways

1. **Signals are cheap.** O(1) subscribe/unsubscribe, no GC pressure. Don't avoid them for performance.
2. **Memos are optimization boundaries.** They stop propagation when values don't change. Use them strategically.
3. **Stores only track what you read, where you read it.** Reading outside reactive contexts is free. The `$NODE`/`$HAS` split prevents false notifications.
4. **Components run once.** There is no re-render. The reactive graph updates itself. This is fundamentally different from React/Vue.
5. **Static JSX is free.** `template()` + `cloneNode` means static structure costs almost nothing at runtime.
6. **Transitions are parallel timelines**, not delayed updates. The real world is frozen while the shadow world computes.
