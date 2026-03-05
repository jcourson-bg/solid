# The Action Pattern

> Reads are computations. Writes are actions. Solid v2 gives each a clear home.

## The problem actions solve

In most apps, you need to do things like "add a todo" or "update a profile." This involves:

1. Showing the user something happened immediately (optimistic UI)
2. Sending the change to the server (async)
3. Handling success (refresh the data)
4. Handling failure (roll back the optimistic change)

In v1, you'd cobble this together with manual flags, try/catch blocks, and `refetch()` calls. In v2, there's a structured pattern for it.

---

## The mental model: a three-step recipe

Every mutation follows the same recipe:

```
1. OPTIMISTIC  →  "Show it now" (instant feedback)
2. YIELD       →  "Do the real work" (server call)
3. REFRESH     →  "Update from truth" (recompute derived data)
```

`action()` gives you a container for this recipe, and generator syntax makes the steps read top-to-bottom:

```js
const addTodo = action(function* (text) {
  // Step 1: optimistic — user sees it immediately
  setOptimisticTodos(s => { s.push({ text, done: false }); });

  // Step 2: yield — wait for the server
  yield api.addTodo({ text });

  // Step 3: refresh — get the real data
  refresh(todos);
});
```

When you call `addTodo("Buy milk")`, the user sees the new todo *instantly*. Then the server request happens in the background. When it completes, the real server data replaces the optimistic version.

---

## Why generators?

You might wonder why `action` uses `function*` (generators) instead of `async function`. The reason is control: `yield` lets the action runtime manage the transition context between steps, while `await` would lose that context.

But if you prefer async/await syntax, async generators work too:

```js
const addTodo = action(async function* (text) {
  setOptimisticTodos(s => { s.push({ text, done: false }); });

  const result = await api.addTodo({ text });
  yield; // resume in the action's transition context

  refresh(todos);
  return result;
});
```

The `yield` after `await` is the key — it tells the action "I'm back, continue in the same transition."

---

## Optimistic primitives: temporary state that reverts

### `createOptimistic` — an optimistic signal

It looks just like `createSignal`, but writes made during an action are treated as **temporary**. They show up immediately for the user, but when the action's transition completes, the optimistic writes are discarded and the real value (from `refresh`) takes over.

```js
const [name, setName] = createOptimistic("Alice");

const updateName = action(function* (newName) {
  setName(newName);              // user sees "Bob" immediately
  yield api.updateName(newName); // server confirms
  // optimistic write auto-reverts, real data takes over
});
```

If the server call fails, the optimistic write reverts automatically. The user sees "Alice" again.

### `createOptimisticStore` — an optimistic store

Same idea, but for stores. Often derived from a server data source:

```js
// Source of truth: server data
const [todos] = createStore(() => api.getTodos(), []);

// Optimistic layer on top
const [optimisticTodos, setOptimisticTodos] = createOptimisticStore(
  () => api.getTodos(),
  []
);
```

The UI reads from the optimistic store, which shows server data by default but can be temporarily overwritten during an action.

---

## A complete example: a todo app

Let's build a full add/toggle/delete flow:

```js
// Server-derived store (the source of truth)
const [todos] = createStore(() => api.getTodos(), []);

// Optimistic layer
const [viewTodos, setViewTodos] = createOptimisticStore(
  () => api.getTodos(),
  []
);

// Action: add a todo
const addTodo = action(function* (text) {
  // Optimistic: add it to the list immediately
  setViewTodos(s => {
    s.push({ id: crypto.randomUUID(), text, done: false });
  });

  // Server: actually create it
  yield api.addTodo({ text });

  // Refresh: get the real list (with real IDs, timestamps, etc.)
  refresh(todos);
});

// Action: toggle a todo
const toggleTodo = action(function* (id) {
  // Optimistic: flip the done state
  setViewTodos(s => {
    const todo = s.find(t => t.id === id);
    if (todo) todo.done = !todo.done;
  });

  // Server: persist the change
  yield api.toggleTodo(id);

  // Refresh
  refresh(todos);
});

// Action: delete a todo
const deleteTodo = action(function* (id) {
  // Optimistic: remove it from the list
  setViewTodos(s => {
    const idx = s.findIndex(t => t.id === id);
    if (idx !== -1) s.splice(idx, 1);
  });

  // Server: delete it
  yield api.deleteTodo(id);

  // Refresh
  refresh(todos);
});
```

And the UI:

```jsx
function TodoApp() {
  let input;
  const pending = () => isPending(() => viewTodos);

  return (
    <div>
      <form onSubmit={(e) => {
        e.preventDefault();
        addTodo(input.value);
        input.value = "";
      }}>
        <input ref={el => input = el} />
        <button type="submit">Add</button>
      </form>

      <Show when={pending()}>
        <div class="saving-indicator">Saving...</div>
      </Show>

      <Loading fallback={<TodoSkeleton />}>
        <For each={viewTodos}>
          {(todo) => (
            <div class={["todo", { done: todo().done }]}>
              <span onClick={() => toggleTodo(todo().id)}>
                {todo().text}
              </span>
              <button onClick={() => deleteTodo(todo().id)}>
                Delete
              </button>
            </div>
          )}
        </For>
      </Loading>
    </div>
  );
}
```

What the user experiences:
- **Add**: The todo appears instantly. If the server fails, it disappears.
- **Toggle**: The checkbox flips instantly. If the server fails, it flips back.
- **Delete**: The todo vanishes instantly. If the server fails, it reappears.
- **First load**: A skeleton shows until the server responds.
- **Background refresh**: A subtle "Saving..." indicator, but the list stays interactive.

---

## `refresh`: telling the system to recompute

`refresh()` is the bridge between actions and data. After your server call, you tell the system "the source of truth may have changed — please recompute":

```js
// Refresh a specific derived store/memo
refresh(todos);

// Refresh a specific computation expression
refresh(() => api.getUserProfile(userId()));
```

It's like `refetch()` from v1's `createResource`, but it works with any derived computation, not just resources.

---

## When NOT to use actions

Actions are for **mutations** — things that change server state. You don't need them for:

- **Simple local state**: `setCount(c => c + 1)` in a click handler is fine
- **Form input**: Two-way binding doesn't need an action
- **Derived state**: That's what `createMemo` and `createStore(fn)` are for
- **Data fetching**: That's just `createMemo(() => fetchData())` + `<Loading>`

Actions are specifically for the "optimistic write → server call → refresh" pattern. If you're not talking to a server, you probably don't need one.

---

## The flow, visualized

```
User clicks "Add Todo"
  │
  ▼
addTodo("Buy milk") called
  │
  ├─→ setOptimisticTodos(...)   ← User sees the new todo NOW
  │
  ├─→ yield api.addTodo(...)    ← Server request in background
  │     │
  │     ├─ Success:
  │     │    refresh(todos)      ← Fetch real data, replace optimistic
  │     │
  │     └─ Failure:
  │          Optimistic write    ← Automatically reverted
  │          auto-reverts          (todo disappears from list)
  │
  ▼
Done
```

---

## Quick FAQ

**Q: What happens if the user triggers multiple actions at once?**

They run concurrently. Each action's optimistic writes are independent. If action A fails, only A's optimistic writes revert — B's are unaffected.

**Q: Can I show a loading state for a specific action?**

Use `isPending` scoped to the data that action affects:

```js
const saving = () => isPending(() => viewTodos);
```

**Q: What if I don't need optimistic UI?**

Skip the optimistic step. Just yield the server call and refresh:

```js
const addTodo = action(function* (text) {
  yield api.addTodo({ text });
  refresh(todos);
});
```

The user won't see the change until the server confirms, but `isPending` will tell them something is happening.

**Q: How is this different from SolidStart's `action()`?**

SolidStart 1.x had a routing-layer `action` for form submissions and server functions. Solid v2's `action()` is a core reactive primitive that works anywhere — client-only, with SolidStart, or in any other setup.
