---
title: "Write a feature's pure helpers and constants in its utils folder from the start"
status: proposed
category: Project structure
description: "Pure functions and constants start life in <feature>/utils/, one file per concern, never inside a component or hook; hooks and components import them from there."
enforced_by: Code review
ai_drafted: false
author: Drew Hoffer
date: 2026-12-09
revisions:
  - date: 2026-12-09
    by: AI (Claude)
    change: "Opened as an empty draft: title and description only"
  - date: 2026-12-10
    by: AI (Claude)
    change: "Drafted the page from the campaigns and lifecycle folders and the osb-faro-web layout"
  - date: 2026-12-10
    by: AI (Claude)
    change: "Took types out of the rule, made utils/ the starting place for helpers and limited it to named functions, from Drew Hoffer's review"
  - date: 2026-12-11
    by: Drew Hoffer
    change: "Reviewed and approved the draft"
---

## Description

A pure function or a constant of a feature is written in that feature's `utils/` folder from the start, not inside a component or hook file:

- one file per concern for helpers, named after what it does: `utmParameters.ts`, `lifecyclePayload.ts`, `stageTrigger.ts`
- `<feature>/utils/constants.ts` for constants
- their tests in `<feature>/utils/__tests__/`, next to them

This holds even when only one component uses the helper today. The rule is about named functions: once a calculation gets a name of its own, it goes in `utils/`. Hooks and components import from `utils/` with an absolute path (`campaigns/utils/utmParameters`). Nothing in `utils/` imports a hook or a component.

Only pure code goes in `utils/`: no React, no JSX, no hooks, no API calls. A file that renders or holds state is a component or a hook, even if it's small.

### What is left alone

- **Types.** Where a feature's types live is not decided yet and is left to its own rule.
- **Inline expressions.** A short expression written where it is used (`items.length > 0`) stays there. Whether a small calculation deserves a name, and so a place in `utils/`, is a judgment call for the author and the reviewer.
- **Code shared across features.** It goes in `shared/`, not in one feature's `utils/`.

## Rationale

A helper written inside a component is tested through that component: to check one calculation, the test renders the component, its providers and its mocks. Written in `utils/`, the same helper is tested with a plain function call. `groupUtmParameters` started inside a hook; in `campaigns/utils/utmParameters.ts` its test is a few lines with no render.

Starting there also keeps imports pointing one way. Components and hooks depend on `utils/`, and `utils/` depends on nothing in the feature. A helper left in a component file sooner or later gets imported by a hook, and then the hook breaks when the component is moved or split. Moving a helper out after the fact is a refactor nobody schedules; writing it in `utils/` costs nothing.

`campaigns/` and `lifecycle/` already work this way. `lifecycle/utils/` holds `constants.ts` and one file per concern (`lifecyclePayload.ts`, `lifecycleValidation.ts`, `stageTrigger.ts`), each with tests in `utils/__tests__/`. The rest of osb-faro-web is mixed. Of the ten product areas under `src/main/js`, four have a top-level `utils/` (`campaigns`, `event-analysis`, `lifecycle`, `segment`), `experiments/` has a singular `util/`, and the others have none. There are 27 loose `utils.*` or `util.*` files elsewhere, such as `settings/components/data-source/utils.tsx`, which holds a hook that renders a modal. (Counted with `find` on `src/main/js`, 2026-12-10.)

## Examples

### ✅ Good

```text
src/main/js/campaigns/
	components/
		UtmParametersCard.tsx
	hooks/
		useCampaignUtmParameters.ts
	utils/
		__tests__/
			utmParameters.ts
		constants.ts
		utmParameters.ts
```

```tsx
// campaigns/hooks/useCampaignUtmParameters.ts
import {groupUtmParameters} from 'campaigns/utils/utmParameters';
```

### 🚫 Bad

```tsx
// campaigns/hooks/useCampaignUtmParameters.ts
const groupUtmParameters = (parameters) => {
	// tested only by rendering whatever uses the hook
};
```

```tsx
// campaigns/hooks/useCampaignUtmParameters.ts
import {groupUtmParameters} from 'campaigns/components/UtmParametersCard';
```

```text
src/main/js/settings/components/data-source/
	utils.tsx   # a hook that returns JSX, in a file named utils
```

```text
src/main/js/experiments/
	util/       # singular: utils/ like every other feature
```

## Open questions

- **How deep?** `settings/` has `utils/` folders inside sub-features (`settings/recommendations/utils/`, `settings/data-sources/connectors/utils/`). Is a `utils/` per sub-feature fine, or only one per top-level feature?
- **`utils/utils.ts`.** `segment/segment-editor/dynamic/utils/utils.ts` and `individual/profile/pages/utils/utils.tsx` are a catch-all inside the folder. Should the rule forbid that name?
- **The existing `util/` and loose `utils.*` files.** Move them when touched, or leave them?

## References

- Blitz.js docs: [File Structure](https://blitzjs.com/docs/file-structure) (shared code lives inside a feature's "domain context" folder)
- Rule: [dir-plural-domains](/rules/dir-plural-domains/) (the plural `utils/`, not `util/`)
- `osb-faro-web/src/main/js/campaigns/utils` and `lifecycle/utils`, LPD-106802 branch
