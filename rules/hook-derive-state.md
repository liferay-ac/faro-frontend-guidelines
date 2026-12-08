---
title: Derive values during render instead of syncing them with an effect
status: proposed
category: Hooks
description: A value computed from props or state is calculated during render, and a change the parent must know about is reported from the event that caused it, never copied into state or sent up by an effect.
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

An effect is for synchronizing with something outside React: the DOM, a timer, a subscription, a request. It is not for moving data between React values. In particular:

- **Derive, don't copy.** A value that can be calculated from props or state is calculated during render (with `useMemo` if it is expensive), not kept in its own `useState` and updated by an effect.
- **Don't initialize state from a prop that can change** (`useState(channel.name)`) unless the prop is only an initial value. Name it `initial…` or `default…`, or reset the component with a `key`.
- **Report to the parent from the event.** Call `onChange` or `onDecision` in the handler that caused the change, not in an effect that watches the state.
- **Don't chain effects** where one effect sets state that only triggers another effect.

## Rationale

Every value synced by an effect renders twice, first stale and then correct, and can get out of step with its source when the source changes in a way the effect doesn't watch. Parents that get data from a child's effect re-render once more and can loop when they pass a new callback down.

On 2026-12-07 React Doctor found about 30 of these patterns in osb-faro-web (`no-derived-useState`, `no-adjust-state-on-prop-change`, `no-pass-data-to-parent`, `no-pass-live-state-to-parent`, `no-prop-callback-in-effect`, `no-effect-chain`, `no-initialize-state`). For example:

- `settings/channels/pages/View.tsx` copies `channel.name` and `channel.permissionType` into state, so the page keeps showing the old values when it receives another channel.
- `shared/components/TrackingConsentBanner.tsx` reports a stored consent to its parent from an effect, so the parent finds out one render late.

### What is left alone

- Form state that starts from a prop and then belongs to the user, when the prop is named or documented as an initial value.
- Writing to an external store (Redux, Apollo cache) from an effect that responds to a request finishing.

## Examples

### ✅ Good

```tsx
const ChannelView = ({channel}) => {
	const [draftName, setDraftName] = useState<string>();

	const name = draftName ?? channel.name;
	// …
};

// or reset the whole form when the channel changes
<ChannelView channel={channel} key={channel.id} />;
```

```tsx
const TrackingConsentBanner = ({consent, onDecision}) => {
	if (consent) {
		return null;
	}

	const handleDecision = (accepted: boolean) => () => {
		new Pendo().setUserConsent(accepted);

		onDecision(accepted ? TrackingConsentValues.Accepted : TrackingConsentValues.Declined);
	};
	// …
};
```

### 🚫 Bad

```tsx
// settings/channels/pages/View.tsx: stale when the channel prop changes
const [name, setName] = useState(channel.name);
const [permissionType, setPermissionType] = useState(channel.permissionType);
```

```tsx
// shared/components/TrackingConsentBanner.tsx: data sent up by an effect
const consent = new Pendo().getUserConsent();

useEffect(() => {
	if (consent) {
		onDecision(consent);
	}
}, [consent, onDecision]);
```

```tsx
const [fullName, setFullName] = useState('');

useEffect(() => {
	setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);
```

## References

- LPD-119875: Fix effect bugs reported by React Doctor
- [You might not need an effect](https://react.dev/learn/you-might-not-need-an-effect)
