---
title: Name domain directories with a plural noun
status: proposed
category: Project structure
description: Each product area under src/main/js is named for the things it holds, in the plural (campaigns, contacts, segments), the way fragments/ already names them.
enforced_by: Code review
ai_drafted: true
author: Drew Hoffer
date: 2026-12-03
revisions:
  - date: 2026-12-03
    by: AI (Claude)
    change: "Drafted from Drew Hoffer's convention, stated in conversation, and the current osb-faro-web directory layout"
---

## Description

A **domain directory** is a top-level directory under `osb-faro-web/src/main/js` that holds one product area: its pages, components, hooks, queries and utils. Its name is the plural of the thing the area manages, in kebab case:

- `campaigns/`, `contacts/`, `experiments/`, `sites/`, `assets/`
- a new area for accounts is `accounts/`, not `account/`

The name is plural even when a page inside shows one item: the campaign detail page lives in `campaigns/pages/`.

### What is left alone

- **Directories that aren't a product area**: `shared/`, `test/`, `types/`, `custom-types/`, `route-middleware/`, `cerebro-shared/`, `fragments/`.
- **Directories inside a domain** (`components/`, `hooks/`, `pages/`, `hoc/`, `util/`). Whether those are plural too is an open question below.

## Rationale

The code already uses the plural for every section in one place. `fragments/` has one directory per section, and all of them are plural: `accounts`, `assets`, `campaigns`, `events`, `individuals`, `lifecycles`, `segments`, `settings`, `sites`, `tests`, `workspaces`. The top-level domain directories mostly match, with four exceptions: `segment/`, `individual/`, `lifecycle/` and `event-analysis/`. So `fragments/segments/` renders pages from `segment/`, and `fragments/individuals/` from `individual/`.

With one form, the path follows from the section's name and nobody has to remember which areas are the singular ones. (Counted with `ls` on `src/main/js` and `src/main/js/fragments`, on the LPD-106802 branch, 2026-12-03.)

## Examples

### ✅ Good

```text
src/main/js/
	campaigns/
		components/
		hooks/
		pages/
```

```text
src/main/js/
	segments/
		segment-editor/
		pages/
```

```text
src/main/js/
	shared/      # not a domain: left alone
```

### 🚫 Bad

```text
src/main/js/
	segment/
		pages/
```

```text
src/main/js/
	individual/
		dashboard/
		profile/
```

```text
# plural in fragments/, singular at the top: two names for one section
src/main/js/
	fragments/lifecycles/
	lifecycle/
```

## Open questions

- **Rename the four singular domains** (`segment/`, `individual/`, `lifecycle/`, `event-analysis/`), or apply the rule only to new ones? A rename touches every import from them, and `git log --follow` is needed to trace their history afterwards.
- **What is the plural of `event-analysis/`?** `event-analyses/`, or does the area become `events/` to match `fragments/events/`?
- **Directories inside a domain.** Most domains use `hocs/` and `utils/`, but `contacts/` and `shared/` have `hoc/`, and `experiments/` and `shared/` have `util/`. Should the plural rule cover those too?
- **The category.** This is the first "Project structure" rule. Is that the right category, or should naming rules live elsewhere?
- **Where the evidence ends.** The rationale rests on `fragments/` and the majority of domains. Is there a decision or a PR where the team chose the plural that this page should cite?

## References

- Drew Hoffer, convention stated in conversation, 2026-12-03
- `osb-faro-web/src/main/js` and `src/main/js/fragments` directory listings, LPD-106802 branch
