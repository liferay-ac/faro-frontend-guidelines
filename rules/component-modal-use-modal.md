---
title: "Hold a Clay modal's open state in useModal, and use useDisclosure for everything else"
status: proposed
category: Components
description: "A ClayModal is opened and closed with the open and onOpenChange that useModal returns, with no state of our own; popovers, alerts and expanders use useDisclosure."
enforced_by: Code review
ai_drafted: false
author: Drew Hoffer
date: 2026-12-09
revisions:
  - date: 2026-12-09
    by: AI (Claude)
    change: "Opened as an empty draft: title and description only"
  - date: 2026-12-11
    by: AI (Claude)
    change: "Drafted the page from Clay's useModal types and the osb-faro-web code"
  - date: 2026-12-11
    by: Drew Hoffer
    change: "Reviewed and approved the draft"
---

## Description

There is one place for open/closed state, and which one depends on what opens:

- **A `ClayModal`:** call `useModal()` with no arguments and use what it returns. Render the modal when `open` is true, open it with `onOpenChange(true)`, and pass `observer` to `<ClayModal>`. Don't keep a `useState` of our own for it, and don't pass `onClose` into `useModal`.
- **Anything else that opens and closes** (a popover, an alert, an expander, a dropdown we control): use `useDisclosure` from `shared/hooks/useDisclosure`. It returns `isOpen`, `open`, `close`, `toggle` and `setIsOpen`.

When whether to open is only known at runtime, call `setIsOpen(value)` rather than branching around `open()`.

### What is left alone

- **Modals that are always open while mounted.** `MountedModal`, `ConfirmationDialog` and `LoadingModal` call `useModal({defaultOpen: true})` because their parent decides whether they exist. That is the right use of `defaultOpen`.
- **Components that only receive `observer` and `onClose` as props.** The modal body doesn't own the state; the component that calls `useModal` does.
- **Booleans that aren't open/closed state**, such as `submitting` or `submitDisabled`.

## Rationale

`useModal` already holds the modal's open state. Its own type definition marks the `onClose` option as deprecated since Clay 3.52.0, with the instruction to "use the `open` and `onOpenChange` properties of the hook return and remove its state." A second `useState` next to it means two values that both claim to say whether the modal is open, and closing through the one we own bypasses Clay's close animation.

Most of osb-faro-web already does this: 76 calls are a plain `useModal()`. The old pattern is left in a few places, such as `experiments/pages/ExperimentOverviewPage.tsx` (a `visibleDeleteModal` state plus `useModal({onClose})`) and `contacts/pages/account/components/AccountInfo.tsx` with `AccountDetailsModal.tsx`.

For everything that isn't a modal, `useDisclosure` (added in LPD-114554) gives the same `open`/`close`/`toggle` vocabulary everywhere instead of a hand-written `useState(false)` with its own setter names: `showAlert`, `openAlert`, `visible…`. Nothing outside its own test uses it yet, so this rule is where it starts being used. (Counted with `grep` on `src/main/js`, 2026-12-11.)

## Examples

### ✅ Good

```tsx
const {observer, onOpenChange, open} = useModal();

return (
	<>
		<ClayButton onClick={() => onOpenChange(true)}>
			{Liferay.Language.get('delete')}
		</ClayButton>

		{open && (
			<DeleteExperimentModal
				observer={observer}
				onClose={() => onOpenChange(false)}
			/>
		)}
	</>
);
```

```tsx
const {close, isOpen, open} = useDisclosure();

return (
	<>
		<ClayButton onClick={open}>{Liferay.Language.get('show-details')}</ClayButton>

		{isOpen && <ClayAlert onClose={close}>…</ClayAlert>}
	</>
);
```

### 🚫 Bad

```tsx
const [visibleDeleteModal, setVisibleDeleteModal] = useState(false);

const {observer, onClose} = useModal({
	onClose: () => setVisibleDeleteModal(false),
});
```

```tsx
const [showAlert, setShowAlert] = useState(false);
```

## Open questions

- **Rendering when closed.** Clay's docs render `{open && <ClayModal …>}`. Should the rule require that, or is a modal that is always mounted and hidden fine?
- **Moving the old pattern.** Fix the deprecated `useModal({onClose})` calls when touched, or in one pass? There are only a handful.
- **Dropdowns.** `ClayDropDown` has its own `active`/`onActiveChange`. Should those keep Clay's own state, like modals, instead of `useDisclosure`?

## References

- Clay: [Modal](https://clayui.com/docs/components/modal) (`useModal`, `open` and `onOpenChange`)
- `@clayui/modal` 3.166.0, `lib/useModal.d.ts`: `onClose` is "@deprecated since v3.52.0 - use the `open` and `onOpenChange` properties of the hook return and remove its state."
- `osb-faro-web/src/main/js/shared/hooks/useDisclosure.ts` (LPD-114554)
