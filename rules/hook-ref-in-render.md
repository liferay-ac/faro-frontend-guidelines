---
title: Read and write ref.current only in effects and event handlers
status: proposed
category: Hooks
description: Render code doesn't branch on ref.current or return it; a value that render needs lives in state or is derived, and a ref holds only what handlers and effects use.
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

A ref is a box React doesn't track: changing `ref.current` doesn't re-render, and render doesn't see the new value until something else re-renders. So:

- render code (the component body and the JSX) doesn't read `ref.current` to decide what to show or what a hook returns;
- a value that render needs is state, or is derived from props and state;
- effects and event handlers read and write refs freely.

### What is left alone

- **The "latest value" ref**: `callbackRef.current = callback` as the last statement before the handlers, so a handler that a library froze on the first render calls the current callback. `shared/components/DateInput.tsx` and `shared/hooks/useRequest.ts` do this with a comment that says why, and it is fine as long as nothing in render reads the ref back. Prefer writing it in a `useLayoutEffect` in new code.

## Rationale

Values read from a ref during render are one render behind, or never update the screen at all, and with React 18's concurrent rendering a render that React throws away can still have written the ref.

On 2026-12-07 React Doctor found 7 refs read during render in osb-faro-web. `shared/hooks/useDeepEqualEffect.ts` is the clearest: it compares the dependencies with `ref.current` in render, writes the ref, and returns it as the effect's dependency array.

## Examples

### ✅ Good

```tsx
const [isOpen, setIsOpen] = useState(false);

return isOpen ? <Menu onClose={() => setIsOpen(false)} /> : null;
```

```tsx
const onBlurRef = useRef(onBlur);

useLayoutEffect(() => {
	onBlurRef.current = onBlur;
});

const handleClose = () => onBlurRef.current?.();
```

### 🚫 Bad

```tsx
// shared/hooks/useDeepEqualEffect.ts: render reads and writes the ref and returns it
function useUpdateValueOnChange<T>(value: T): T | undefined {
	const ref = React.useRef<T>();

	if (!isEqual(value, ref.current)) {
		ref.current = value;
	}

	return ref.current;
}
```

```tsx
const isOpenRef = useRef(false);

return isOpenRef.current ? <Menu /> : null;
```

## Open questions

- **Keep this rule, or fold it into hook-derive-state?** It has fewer cases than the others, and the latest value exception needs judgment in review.
- **The latest value pattern.** Do we accept writing the ref during render, as `DateInput` does today, or require `useLayoutEffect` in new code?

## References

- LPD-119874: Fix hook and ref misuse reported by React Doctor
- [Referencing values with refs: best practices](https://react.dev/learn/referencing-values-with-refs#best-practices-for-refs)
