---
title: Key list items by a stable id, not by their array index
status: proposed
category: Components
description: The key of an item rendered from an array is an id that stays with that item (an entity id, a name, a date), not the position the item has in the array.
enforced_by: Code review
ai_drafted: true
author: Adriano Interaminense
date: 2026-12-08
revisions:
  - date: 2026-12-08
    by: AI (Claude)
    change: "Drafted from the React Doctor run on osb-faro-web (LPD-117910)"
---

## Description

When JSX maps over an array, each item's `key` is a value that belongs to the item and is unique among its siblings: the entity's `id`, a unique `name` or `value`, a date. The index from `map((item, i) => …)` is not a key, and neither is a value built from it (`` `row-${i}` ``) or a random one (`uuid()` in render).

When the data has no unique field, combine the fields that make it unique, or add an id where the data is loaded.

## Rationale

React uses the key to match an item with the component and DOM it rendered last time. With the index as the key, removing, inserting or sorting items hands one item's state to another: an input keeps the text typed into the row that used to be in its place, an open row stays open on the wrong item, and an animation runs on the wrong element.

On 2026-12-07 React Doctor found 67 index keys in osb-faro-web. Many are in charts and percentage columns that never reorder, which is harmless (see below), but not all of them. `settings/components/data-transformation-list/index.jsx` renders one `Row` per mapped field with `key={i}`; each `Row` keeps its own suggestion query and preview state, and rows can be removed. Removing a row gives its state to the row below it.

### What is left alone

- Lists that are rebuilt from the same data in the same order, never insert, remove or sort items, and whose items hold no state, such as `PercentOfCell`'s percentage column or the skeleton rows of a loading state. An index key there is harmless; add a comment saying so.

## Examples

### ✅ Good

```tsx
{segments.map((segment) => (
	<SegmentRow key={segment.id} onRemove={handleRemove} segment={segment} />
))}
```

```tsx
// a constant list that never changes order and holds no state: the index is fine
{data.map(({value}, i) => (
	// eslint-disable-next-line react/no-array-index-key
	<li key={i}>
		<DataValue type="percent" value={getFinitePercent(value, totalValue)} />
	</li>
))}
```

### 🚫 Bad

```tsx
// settings/components/data-transformation-list/index.jsx: rows keep state and can be removed
{fieldsIList.map((fieldIMap, i) => (
	<Row
		fieldIMap={fieldIMap}
		index={i}
		key={i}
		onChange={this.handleChange}
		onRemove={this.handleRemove}
	/>
))}
```

```tsx
{segments.map((segment) => (
	<SegmentRow key={uuid()} segment={segment} />
))}
```

## Open questions

- **Lint it?** `react/no-array-index-key` exists in `eslint-plugin-react`, but the Liferay config doesn't turn it on, so it would be a module-local rule. It also flags the harmless cases above, which then need a disable comment.

## References

- LPD-119876: Avoid needless re-renders and unstable list keys
- [Rendering lists: keeping list items in order with key](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key)
