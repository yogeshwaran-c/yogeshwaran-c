---
title: "A hidden column is not a deleted column: how responsive erased defaultSortOrder in Ant Design's Table"
date: 2026-12-16
tags: [react, ant-design, responsive, debugging, open-source]
canonical: https://yogeshwaran.com/blog/2026-12-ant-design-table-responsive-sort-order
pr: https://github.com/ant-design/ant-design/pull/58008
status: published
publishOn: 2026-12-16
---

## Hook

Declare an Ant Design Table column like this:

```typescript
{
  title: 'Age',
  dataIndex: 'age',
  sorter: (a, b) => a.age - b.age,
  defaultSortOrder: 'descend',
  responsive: ['md'],
}
```

On a desktop viewport, everything works: the column renders, the table opens sorted by age, descending. Open the same page on a phone and the column politely hides itself — and the table renders *unsorted*. Now rotate the phone, or widen the window past the `md` breakpoint: the Age column comes back, but the sort doesn't. It was lost on first render, permanently.

The bug report for this was filed in November 2021. The fix merged in June 2026. This bug outlived four major versions not because it was deep, but because it was invisible at the breakpoint where developers live.

## What broke

Inside `InternalTable`, the `responsive` property does its work early: columns whose breakpoint doesn't match are filtered out of `mergedColumns`. Everything downstream consumes that filtered array — including `useSorter`, the hook that owns sorting:

```typescript
// how the sorter seeded its state — from the responsive-FILTERED set
const [sortStates, setSortStates] = React.useState(() =>
  collectSortStates(mergedColumns, true),
);
```

That's a `useState` initializer, so it runs exactly once, at mount. If the viewport is narrow at that moment, the Age column isn't in `mergedColumns`, its `defaultSortOrder` is never collected, and there is no second chance — defaults are, by definition, initial state. The column reappearing at a wider breakpoint changes what's rendered, not what was seeded.

And it wasn't just defaults. The same filtered array fed two more decisions:

- **Controlled sorting:** `sortOrder` is re-collected from `mergedColumns` every render, so a controlled sort on a responsive-hidden column simply didn't exist as far as the data was concerned.
- **State cleanup:** in uncontrolled mode the hook pruned stale entries with `sortStates.filter(key in mergedColumns)` — logic meant to drop state for columns you *removed*. But a column hidden by a breakpoint has the same signature as a column that's gone. Sort by Age on desktop, narrow the window, and your chosen sort was garbage-collected along with the view.

One array was doing two jobs: *the columns to draw* and *the columns that exist*. The responsive filter is a presentation concern, but it ran upstream of the data model, so hiding became forgetting. Users saw the worst version of this: the same URL showing differently ordered data on phone and desktop, with no error anywhere.

## What I thought the fix was (wrong first, as always)

The obvious patch: stop filtering before the sorter — hand `useSorter` the full column list. That dies quickly, because `useSorter` doesn't just read state, it renders: its `injectSorter` pass decorates column headers with sort icons and click handlers. Feed it unfiltered columns and hidden columns grow visible affordances again. The hook genuinely needs the filtered set *for rendering*.

The next idea: re-collect defaults when the column reappears. Also wrong, and worse — now widening the window re-sorts data the user may have deliberately re-ordered. A default that re-applies itself isn't a default anymore; it's a recurring override.

Both dead ends point at the real shape of the problem: the hook had two inputs all along, and it was receiving only one of them.

## The fix

[PR #58008](https://github.com/ant-design/ant-design/pull/58008), +54/−5: `useSorter` gains a `baseColumns` prop — the pre-responsive column set — and uses it everywhere sort *intent* is read, while `mergedColumns` keeps driving everything that's *drawn*:

```diff
+  const collectColumns = baseColumns ?? mergedColumns;
+
   const [sortStates, setSortStates] = React.useState(() =>
-    collectSortStates(mergedColumns, true),
+    collectSortStates(collectColumns, true),
   );
```

The same swap applies to controlled-order collection and to the stale-state filter, so all three failure modes close at once: defaults on hidden columns seed correctly, controlled `sortOrder` applies while hidden, and a user's sort survives a breakpoint change. A hidden column keeps contributing its sort to the data; it just doesn't render a sort icon nobody can see. The `?? mergedColumns` fallback keeps any direct caller of the hook on its old behavior.

A regression test pins the heart of it: render a responsive sorter column below its breakpoint, assert only one header `<th>` exists — and assert the rows are sorted anyway. Visibility and intent, finally tested as separate facts.

## The takeaway

**A filter built for the view must never be the data layer's source of truth.** The moment one filtered array answers both "what do we draw?" and "what exists?", every view-layer decision silently becomes a data-layer decision. Here, a CSS-adjacent concern — breakpoints — was deciding how rows were ordered.

The five-year lifespan is the other lesson. This bug reproduced only when a sorter, a `responsive` declaration, and a narrow viewport lined up — and developers overwhelmingly build and review tables on wide screens. **Bugs that hide at the developer's own breakpoint age better than any other kind.** If your component tree changes shape responsively, test the *behavior* at the breakpoints, not just the layout.

Screenshot-worthy line: **"The column was hidden; the sort was deleted. The table couldn't tell a column you can't see from a column that doesn't exist."**

It's the same species of bug as [September's shared mimetype schema](./2026-09-nestjs-swagger-shared-mimetype-references) — one value quietly serving two roles until the roles disagree — and the silent-disagreement theme [November's post](./2026-11-nestjs-graphql-parenless-arrow-arity) traced between a function and its source text. The pattern keeps paying: find the value with two jobs, and you've usually found the bug.

## Why this PR is a good first OSS contribution

An issue open since 2021 sounds like expert territory. It isn't — age measures reproduction friction, not depth. This one needed three things to line up before anyone saw it, and the fix is 54 lines including comments and a test. Old issues in big repos are often small bugs with awkward repros, which makes them ideal first contributions: the maintainers already triaged them as real, nobody is racing you to them, and a reliable reproduction is half the review done. Sort the issue tracker by oldest open bug, and pick the first one you can reproduce in a sandbox in under an hour.

---

*Written after merging [#58008](https://github.com/ant-design/ant-design/pull/58008) into ant-design/ant-design. Part of an ongoing series on fixes I've shipped to open-source projects — follow at [yogeshwaran.com](https://yogeshwaran.com).*

*See also: [One schema, every mimetype](./2026-09-nestjs-swagger-shared-mimetype-references) — the last time one value held two jobs; there it was an object shared across media types, here an array shared between the view and the data.*
