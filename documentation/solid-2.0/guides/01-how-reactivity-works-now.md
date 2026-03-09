# How Reactivity Works Now

> Think of this as "Solid v2 reactivity explained to someone who knows v1."

## The one sentence version

In Solid v2, when you call a setter, **nothing happens yet**. The world updates on the next microtask — or when you say `flush()`.

---

## Why did this change?

In Solid v1, calling a setter could immediately update everything downstream. This was fast and intuitive for simple cases, but it created headaches:

```js
// v1 problem: partial updates are visible mid-batch
setFirstName("Jane");
// At this exact moment, firstName() is "Jane" but lastName() is still "Doe"
// Any effect that reads both could see this inconsistent state
setLastName("Smith");
```

You could wrap things in `batch()` to fix this, but you had to *remember* to do it. And when async entered the picture (which is huge in v2), synchronous batching didn't make sense at all.

**v2's solution is simple: everything is always batched.** You never have to think about it.

---

## A mental model: the mailbox

Think of signals like a mailbox system:

```
You (event handler)
  │
  │  setCount(5)          ← You drop a letter in the outbox
  │  setName("Alice")     ← Another letter
  │
  │  count()              ← You check your INBOX: still the old value!
  │                         The mail hasn't been delivered yet.
  │
  ▼
[microtask boundary]      ← The mail carrier picks up the outbox
  │                         and delivers everything at once
  ▼
Effects run               ← Everyone reads their updated mail
DOM updates               ← The screen reflects the new state
```

The key insight: **between a setter call and the next microtask, reads return the old value.** This is intentional. It means:

- You never see "half-updated" state
- Effects always see a consistent snapshot
- You don't need `batch()` anymore (it's removed!)

---

## What does this look like in practice?

### The normal case: you don't notice

Most of the time, you're writing event handlers and JSX. The batching is invisible:

```jsx
function Counter() {
  const [count, setCount] = createSignal(0);

  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count()}
    </button>
  );
}
```

This works identically to v1. The click handler sets the count, the microtask fires, the DOM updates. You don't think about batching at all.

### The case where you notice: reading right after writing

```js
const [count, setCount] = createSignal(0);

function handleClick() {
  setCount(1);
  console.log(count()); // 0  ← This surprises people!
}
```

In v1, that `console.log` would print `1`. In v2, it prints `0` because the batch hasn't flushed.

**But do you actually need to read the new value here?** Usually no. You already know what you set it to — you literally just wrote `1`. If you need the value, just use the value you set:

```js
function handleClick() {
  const next = count() + 1;
  setCount(next);
  console.log(next); // 1 — you already have it!
}
```

### The rare case: you need the DOM updated *right now*

Sometimes you need the DOM to reflect a state change before you do something imperative (like focusing an input or measuring a layout). That's what `flush()` is for:

```js
function handleSubmit() {
  setShowInput(true);
  // The input isn't in the DOM yet!

  flush();
  // NOW the DOM is updated

  inputRef.focus(); // works!
}
```

**`flush()` is the escape hatch, not the norm.** If you're calling it often, you're probably fighting the model instead of working with it.

---

## How effects fit in

Effects don't run "when a setter is called." They run **after the batch flushes**. This means all the compute phases (the "what changed?" part) run first, *then* all the apply phases (the "do something about it" part) run.

```
setCount(1)     ← queued
setName("Jo")   ← queued
                ... more code in the current synchronous task ...

── microtask boundary ──

All compute phases run     (figure out what depends on what)
All apply phases run       (do the side effects)
DOM updated                (screen reflects new state)
```

This is a huge deal for async (covered in the async guide), but even for sync code, it means effects always see a complete, consistent state — never a half-update.

---

## Quick FAQ

**Q: Is `flush()` the same as the old `batch()`?**

No, they're almost opposites. `batch()` said "hold updates until this block finishes." `flush()` says "apply all pending updates right now." In v2, everything is already held (batched), so `flush()` is the release valve.

**Q: What if I call `flush()` when nothing is pending?**

Nothing happens. It's a no-op. Safe to call.

**Q: Does this affect how JSX expressions work?**

No. JSX expressions like `{count()}` are wrapped in reactive computations by the compiler. They update after the flush automatically. You just write `{count()}` and it works.

**Q: Is this like React's `setState` batching?**

Similar idea, but more predictable. React batches within event handlers but not in setTimeout/promises (until React 18). Solid v2 batches *everything, always*. And Solid's `flush()` is synchronous and deterministic — you know exactly when it happens.

---

## The rule of thumb

> **Write state. Read state in JSX or effects. Don't try to read "the new value" synchronously after setting it — you already know what you set.**

If that feels weird coming from v1, it'll become second nature quickly. The benefit is that your app never has inconsistent intermediate states, and async "just works."

Next: [Thinking in Split Effects](02-thinking-in-split-effects.md) — how the new effect model completes this picture.
