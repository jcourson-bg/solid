# Thinking in Split Effects

> The new `createEffect` splits "what do I depend on?" from "what do I do about it?" — and that split unlocks everything else in Solid v2.

## The v1 way: one function does everything

In Solid v1, an effect was a single function that tracked dependencies *and* performed side effects:

```js
createEffect(() => {
  document.title = `${count()} items`;
});
```

The reactive system would run this function, notice it reads `count()`, and re-run the whole thing whenever `count` changes. Simple.

But this design has a hidden problem: **the system can't tell which part is "figuring out what changed" and which part is "doing something about it."** It's all one blob.

---

## Why that matters

Imagine the system needs to:

1. Figure out all the dependencies in your app
2. Wait for any async values to resolve
3. *Then* perform side effects in the right order

With a single function, step 1 and step 3 are tangled together. The system can't run the "figuring out" part without also running the "doing something" part. This makes async, `Loading` boundaries, and error handling really hard to get right.

---

## The v2 way: compute, then apply

Solid v2 splits every effect into two phases:

```js
createEffect(
  // Phase 1: COMPUTE — "what do I care about?"
  () => count(),

  // Phase 2: APPLY — "what do I do with it?"
  (value) => {
    document.title = `${value} items`;
  }
);
```

**Phase 1 (compute):**
- Runs inside the reactive tracking system
- Can read signals, memos, stores — anything reactive
- Should be *pure* — no DOM mutations, no fetch calls, no writing to signals
- Returns a value that gets passed to phase 2

**Phase 2 (apply):**
- Receives the value from phase 1
- Runs *after* the batch has flushed and all compute phases are done
- This is where you do real-world stuff: update the DOM, start timers, log things
- Can return a cleanup function

---

## Building intuition: a restaurant kitchen

Think of it like a restaurant:

```
COMPUTE phase = the waiter taking orders
  "Table 3 wants the pasta, table 5 wants the steak"
  Just gathering information. No cooking yet.

APPLY phase = the kitchen executing orders
  Actually making the food, plating it, sending it out.
```

The key insight: **all the orders are collected before any cooking starts.** This means the kitchen has a complete picture and can work efficiently — no partial orders, no confusion about what's needed.

In Solid terms: the runtime runs *all* compute phases first, builds a complete dependency picture, and *then* runs all apply phases. This is what makes `Loading` boundaries and async work correctly.

---

## Practical patterns

### Simple case: watch a value, do something

```js
// "Whenever count changes, update the document title"
createEffect(
  () => count(),
  (value) => {
    document.title = `${value} items`;
  }
);
```

### Multiple dependencies: return an object or array

```js
// "Whenever firstName or lastName changes, update the heading"
createEffect(
  () => ({ first: firstName(), last: lastName() }),
  ({ first, last }) => {
    heading.textContent = `${first} ${last}`;
  }
);
```

### Cleanup: return a function from apply

This is the big ergonomic win. Instead of calling `onCleanup()` somewhere in the middle of your effect, cleanup is the *return value* of the apply phase:

```js
// v1: cleanup buried inside the effect
createEffect(() => {
  const handler = () => console.log(query());
  window.addEventListener("popstate", handler);
  onCleanup(() => window.removeEventListener("popstate", handler));
});

// v2: cleanup is the return value — hard to forget
createEffect(
  () => query(),
  (q) => {
    const handler = () => console.log(q);
    window.addEventListener("popstate", handler);
    return () => window.removeEventListener("popstate", handler);
  }
);
```

The pattern is always: **set something up, return the teardown.** If you've used React's `useEffect` return pattern, this will feel familiar — but it's more precise because the compute phase handles dependency tracking separately.

### No dependencies: just apply on settled

If your apply phase doesn't depend on reactive values (like `onMount` used to work), you can still use `onSettled`:

```js
onSettled(() => {
  inputRef.focus();
  return () => { /* cleanup if needed */ };
});
```

---

## The "what goes where?" decision tree

When you're writing an effect, ask yourself:

```
"Am I READING reactive state?"
  → Put it in the COMPUTE phase (first function)

"Am I DOING something to the outside world?"
  (DOM, network, timers, console, external libraries)
  → Put it in the APPLY phase (second function)

"Am I CLEANING UP a previous side effect?"
  → Return a function from the APPLY phase
```

Here's a more complex example showing the split clearly:

```js
// "When the selected chat room changes, open a WebSocket connection"
createEffect(
  // COMPUTE: what reactive values do I need?
  () => ({ room: currentRoom(), user: currentUser() }),

  // APPLY: what do I actually do?
  ({ room, user }) => {
    const ws = new WebSocket(`wss://chat.example.com/${room}`);
    ws.onopen = () => ws.send(JSON.stringify({ type: "join", user }));

    // CLEANUP: tear down the previous connection
    return () => ws.close();
  }
);
```

---

## Common mistakes and how to fix them

### Mistake: doing side effects in the compute phase

```js
// ❌ BAD: DOM write in compute phase
createEffect(
  () => {
    document.title = count(); // side effect during tracking!
    return count();
  },
  (value) => {}
);

// ✅ GOOD: compute is pure, apply does the work
createEffect(
  () => count(),
  (value) => {
    document.title = `${value} items`;
  }
);
```

### Mistake: trying to read signals in the apply phase for tracking

```js
// ❌ BAD: reading count() in apply won't track it
createEffect(
  () => name(),
  (name) => {
    console.log(name, count()); // count() is NOT tracked here
  }
);

// ✅ GOOD: read everything you need in compute
createEffect(
  () => ({ name: name(), count: count() }),
  ({ name, count }) => {
    console.log(name, count);
  }
);
```

### Mistake: writing to signals from inside an effect

```js
// ❌ BAD: v2 warns about this
createEffect(
  () => count(),
  (value) => {
    setDoubled(value * 2); // writing to a signal from an effect!
  }
);

// ✅ GOOD: derive instead of write
const doubled = createMemo(() => count() * 2);
```

---

## How this connects to everything else

The compute/apply split is the foundation that makes v2's other features possible:

- **Async**: The compute phase can return a Promise. The system knows to wait for it before running apply phases. This is how `Loading` boundaries work.
- **Batching**: All compute phases run in one pass, then all apply phases run. No interleaving.
- **Error boundaries**: If a compute phase throws, the `Errored` boundary catches it *before* any apply phases run for that subtree.
- **Dev warnings**: The system can tell you "hey, you're writing to a signal during a compute phase" because it knows which phase you're in.

If the split feels like extra ceremony at first, think of it as the price of admission for async, boundaries, and all the other v2 features that "just work."

---

## Quick reference

```js
createEffect(
  () => /* compute: read reactive values, return data */,
  (data) => {
    /* apply: side effects using data */
    return () => { /* cleanup */ };
  }
);
```

| | Compute (1st fn) | Apply (2nd fn) |
|---|---|---|
| **When it runs** | During reactive tracking pass | After flush, after all computes |
| **Can read signals?** | Yes (tracked) | Yes, but NOT tracked |
| **Can write to DOM?** | No | Yes |
| **Can write to signals?** | No (warns) | No (warns) — derive instead |
| **Return value** | Passed to apply | Cleanup function (optional) |

Next: [Async Without createResource](03-async-without-create-resource.md) — how the split effect model makes async a natural part of every computation.
