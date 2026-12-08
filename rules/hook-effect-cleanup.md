---
title: Return a cleanup from every effect that subscribes, listens or schedules
status: proposed
category: Hooks
description: An effect that adds a listener, starts a timer, opens a subscription or creates an instance that holds resources returns a function that undoes it.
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

When an effect, or a callback it registers, does any of the following, the effect returns a cleanup function that undoes each of them:

- `addEventListener` on `window`, `document` or an element → `removeEventListener` with the same function;
- `setTimeout` or `setInterval` → `clearTimeout` or `clearInterval`;
- a subscription (`subscribe`, `on`, an observer) → its unsubscribe or `disconnect`;
- an instance that holds listeners or DOM state (`new Clipboard(…)`, a chart, a map) → `destroy`;
- a request whose response sets state → abort it, or ignore the response after cleanup.

## Rationale

React runs an effect's cleanup before the effect runs again and when the component unmounts. Without it, the listener or timer outlives the component: it calls a state setter on an unmounted component, fires twice after a re-render, or keeps the component's closure alive.

On 2026-12-07 React Doctor found 7 effects without cleanup in osb-faro-web, among them `LiferayOverview`, `ConnectSalesforceAuth`, `GeomapCard`, `DownloadReportModal` and `useUnsavedChangesPrompt`. `settings/components/CopyInputValue.tsx` destroys its `Clipboard` but not the 3-second timer its `success` handler starts, so closing the settings page right after a copy sets state on an unmounted component.

### What is left alone

- Effects that only set state or call an API whose result nothing reads after unmount.

## Examples

### ✅ Good

```tsx
useEffect(() => {
	const clipboard = new Clipboard(buttonRef.current);

	let timeoutId: ReturnType<typeof setTimeout>;

	clipboard.on('success', () => {
		setCopyTitle(Liferay.Language.get('copied'));

		timeoutId = setTimeout(
			() => setCopyTitle(Liferay.Language.get('click-to-copy')),
			3000
		);
	});

	return () => {
		clearTimeout(timeoutId);
		clipboard.destroy();
	};
}, []);
```

```tsx
useEffect(() => {
	const handleBeforeUnload = (event: BeforeUnloadEvent) => {
		event.preventDefault();
	};

	window.addEventListener('beforeunload', handleBeforeUnload);

	return () => window.removeEventListener('beforeunload', handleBeforeUnload);
}, []);
```

### 🚫 Bad

```tsx
// settings/components/CopyInputValue.tsx: the timer outlives the component
useEffect(() => {
	const clipboard = new Clipboard(buttonRef.current);

	clipboard.on('success', () => {
		setCopyTitle(Liferay.Language.get('copied'));

		setTimeout(() => {
			setCopyTitle(Liferay.Language.get('click-to-copy'));
			setIsUrlCopied(false);
		}, 3000);
	});

	return () => clipboard.destroy();
}, []);
```

```tsx
useEffect(() => {
	window.addEventListener('beforeunload', handleBeforeUnload);
}, []);
```

## References

- LPD-119875: Fix effect bugs reported by React Doctor
- [Synchronizing with effects: cleanup](https://react.dev/learn/synchronizing-with-effects#how-to-handle-the-effect-firing-twice-in-development)
