# Async Without createResource

> In Solid v2, fetching data isn't a special thing. It's just a memo that happens to return a Promise.

## The paradigm shift in one example

```js
// v1: a special primitive for async
const [user] = createResource(userId, fetchUser);

// v2: a regular memo that returns a promise
const user = createMemo(() => fetchUser(userId()));
```

That's it. No special `createResource`. No `.loading` property. No `.error` property. Just a memo that returns a promise, and the reactive system handles the rest.

---

## Why does this work?

In v2, the reactive graph understands Promises natively. When a computation returns a Promise:

1. The system marks that value as "not ready yet"
2. Any component that tries to *read* that value will **suspend**
3. The nearest `<Loading>` boundary catches the suspension and shows a fallback
4. When the Promise resolves, the value becomes available and the UI renders

This is the same idea as React's Suspense, but integrated directly into Solid's reactive graph rather than being a separate system.

---

## The two states of async data

Here's the key mental model. Async data goes through two distinct phases, and v2 has a different tool for each:

```
Phase 1: INITIAL LOAD
  "I have nothing to show yet."

  Tool: <Loading> boundary
  Shows a spinner/skeleton until data arrives for the first time.


Phase 2: REVALIDATION
  "I have stale data and I'm fetching fresh data."

  Tool: isPending()
  Keeps showing the old UI with a subtle "refreshing..." indicator.
```

These two phases are *different UX situations* and Solid v2 treats them differently. This is a huge improvement over v1's `createResource`, where `.loading` was true for both initial loads and refetches.

---

## `<Loading>`: your spinner boundary

`<Loading>` is the renamed `<Suspense>`. It wraps a subtree that might need async data:

```jsx
function App() {
  const user = createMemo(() => fetchUser(userId()));

  return (
    <Loading fallback={<Spinner />}>
      <Profile user={user()} />
    </Loading>
  );
}
```

**How to think about it:** `<Loading>` is a fence. Inside the fence, components can read async values freely. If any of them aren't ready, the fence shows the fallback instead of the children. Once everything inside is ready, the fence becomes transparent and you see the real content.

### Nesting Loading boundaries

You can nest them to control which parts of the UI show spinners independently:

```jsx
<Loading fallback={<PageSkeleton />}>
  <Header user={user()} />

  <Loading fallback={<FeedSkeleton />}>
    <Feed posts={posts()} />
  </Loading>

  <Loading fallback={<SidebarSkeleton />}>
    <Sidebar friends={friends()} />
  </Loading>
</Loading>
```

In this layout:
- The header, feed, and sidebar all load independently
- If the user data isn't ready, the whole page shows `PageSkeleton`
- Once the user loads, the header appears, but the feed and sidebar show their own skeletons until their data arrives

This is how you get progressive loading UIs without managing a single boolean flag.

---

## `isPending`: the "refreshing..." indicator

Once data has loaded *at least once*, you're in "revalidation" territory. You have stale data, you're fetching fresh data, and you want to tell the user something is happening — but you don't want to replace the whole UI with a spinner.

That's `isPending`:

```jsx
const users = createMemo(() => fetchUsers(filter()));
const refreshing = () => isPending(() => users());

return (
  <>
    {/* Subtle indicator, not a full spinner */}
    <Show when={refreshing()}>
      <div class="refresh-bar">Updating...</div>
    </Show>

    {/* Full spinner only on first load */}
    <Loading fallback={<Spinner />}>
      <UserList users={users()} />
    </Loading>
  </>
);
```

### The timeline of states

Here's what happens as a user navigates your app:

```
1. First visit
   ┌──────────────────────────┐
   │  isPending: false        │  (no stale data to be pending about)
   │  <Loading>: shows fallback│  (data not ready)
   └──────────────────────────┘

2. Data arrives
   ┌──────────────────────────┐
   │  isPending: false        │  (nothing pending)
   │  <Loading>: shows content │  (data ready!)
   └──────────────────────────┘

3. User changes filter (triggers refetch)
   ┌──────────────────────────┐
   │  isPending: TRUE         │  (stale data shown, fresh data loading)
   │  <Loading>: shows content │  (keeps showing OLD content)
   └──────────────────────────┘

4. Fresh data arrives
   ┌──────────────────────────┐
   │  isPending: false        │  (all caught up)
   │  <Loading>: shows content │  (now showing NEW content)
   └──────────────────────────┘
```

Notice step 3: `<Loading>` does NOT go back to the spinner. It keeps the old UI visible while the refetch happens. `isPending` is what tells you "hey, background work is happening."

---

## `latest`: peeking at in-flight values

Sometimes during a transition you want to know *what* is being loaded, even though the new data isn't ready yet. That's `latest`:

```js
const [userId, setUserId] = createSignal(1);
const user = createMemo(() => fetchUser(userId()));

// During a transition, reflects the new userId even before data arrives
const latestId = () => latest(userId);
```

Think of it as: "what would this value be if the transition completed right now?"

A practical use: highlighting the tab that's being loaded:

```jsx
<For each={tabs()}>
  {(tab) => (
    <Tab
      active={tab.id === userId()}
      loading={tab.id === latest(userId) && isPending(() => user())}
    />
  )}
</For>
```

---

## `refresh`: telling the system "the source changed"

After a mutation (adding a todo, updating a profile), you need the system to refetch data. That's `refresh`:

```js
const [todos] = createStore(() => api.getTodos(), []);

async function handleAdd(todo) {
  await api.addTodo(todo);
  refresh(todos);  // "hey, the server data changed, re-run the fetch"
}
```

`refresh` is the replacement for `createResource`'s `refetch()`, but it works with anything — stores, memos, projections. It says "this derived value's source-of-truth has changed; please recompute."

---

## Putting it all together: a real-world example

Here's a searchable, paginated list with good loading UX:

```jsx
function UserDirectory() {
  const [search, setSearch] = createSignal("");
  const [page, setPage] = createSignal(1);

  // Async computation — just a memo that returns a promise
  const results = createMemo(() =>
    api.searchUsers({ query: search(), page: page() })
  );

  // "Is the list being refreshed?"
  const refreshing = () => isPending(() => results());

  return (
    <div>
      <input
        placeholder="Search users..."
        onInput={(e) => setSearch(e.target.value)}
      />

      {/* Refreshing indicator (subtle) */}
      <Show when={refreshing()}>
        <ProgressBar />
      </Show>

      {/* Initial load (full spinner) */}
      <Loading fallback={<UserListSkeleton />}>
        <UserList users={results()} />
        <Pagination
          page={page()}
          onPageChange={setPage}
        />
      </Loading>
    </div>
  );
}
```

What happens:
- **First visit**: `<Loading>` shows the skeleton
- **Data arrives**: The real list appears
- **User types a search**: `isPending` becomes true, `ProgressBar` shows. The old list stays visible (no skeleton flash)
- **New results arrive**: `isPending` becomes false, list updates smoothly
- **User clicks page 2**: Same smooth transition

No `createResource`. No `.loading` flag. No manual state management. The reactive graph and boundaries handle it all.

---

## Comparison: v1 vs v2

Here's the same feature in both versions:

```js
// ─── v1 ───
const [users, { refetch }] = createResource(
  () => ({ query: search(), page: page() }),
  (params) => api.searchUsers(params)
);

// Manual loading state management
<Show when={users.loading && !users()}>
  <Spinner />                    // initial load
</Show>
<Show when={users.loading && users()}>
  <ProgressBar />                // refetching
</Show>
<Show when={users()}>
  <UserList users={users()} />
</Show>

// After mutation
await api.addUser(newUser);
refetch();


// ─── v2 ───
const users = createMemo(() =>
  api.searchUsers({ query: search(), page: page() })
);

const refreshing = () => isPending(() => users());

<Show when={refreshing()}>
  <ProgressBar />                // refetching
</Show>
<Loading fallback={<Spinner />}> // initial load
  <UserList users={users()} />
</Loading>

// After mutation
await api.addUser(newUser);
refresh(users);
```

The v2 version has no special async primitive, no manual `loading` checks, and the initial-load vs. refetch distinction is handled by the framework instead of by you.

---

## Quick FAQ

**Q: What if I have an async computation that doesn't need a Loading boundary?**

If the computation has a fallback value (e.g., `createStore(() => api.getItems(), [])`), the empty array is available immediately. `<Loading>` only activates when a read actually suspends (returns nothing).

**Q: Can I have async inside async?**

Yes. Memos can depend on other async memos. The system figures out the dependency chain and suspends at the appropriate `<Loading>` boundary.

**Q: What about error handling?**

Wrap your `<Loading>` in an `<Errored>` boundary:

```jsx
<Errored fallback={(err, reset) => <ErrorUI error={err} retry={reset} />}>
  <Loading fallback={<Spinner />}>
    <MyAsyncContent />
  </Loading>
</Errored>
```

If the async computation throws (or the Promise rejects), `<Errored>` catches it.

**Q: Does this work with AbortController / cancellation?**

The effect cleanup pattern handles this:

```js
createEffect(
  () => ({ id: userId() }),
  ({ id }) => {
    const controller = new AbortController();
    fetchUser(id, { signal: controller.signal });
    return () => controller.abort();
  }
);
```

But for data fetching, you usually just use `createMemo` and let the system manage it.

Next: [Stores and the Draft-First Model](04-stores-and-drafts.md) — how updating stores just got a lot more natural.
