---
title: Name domain directories with a plural noun
status: proposed
category: Project structure
description: Each product area under src/main/js is named for the things it holds, in the plural (campaigns, contacts, segments), the way fragments/ already names them.
enforced_by: Code review
ai_drafted: false
author: Drew Hoffer
date: 2026-12-03
revisions:
  - date: 2026-12-03
    by: AI (Claude)
    change: "Drafted from Drew Hoffer's convention, stated in conversation, and the current osb-faro-web directory layout"
  - date: 2026-12-10
    by: Drew Hoffer
    change: "Formalized by a human"
---

## Description

A **domain directory** is a top-level directory under `osb-faro-web/src/main/js` that holds one product area: its pages, components, hooks, queries and utils. Its name is the plural of the thing the area manages, in kebab case:

- `campaigns/`, `contacts/`, `experiments/`, `sites/`, `assets/`
- a new area for accounts is `accounts/`, not `account/`

The name is plural even when a page inside shows one item: the campaign detail page lives in `campaigns/pages/`.


## Rationale

The convention comes from Rails. There, a resource's controller is plural (`ClientsController`, not `ClientController`) and its views live in a plural directory, `app/views/products/`, which also holds the page for a single product (`show.html.erb`). The directory names the collection, and every page about it, list or detail, lives there. Rails gets this from convention over configuration: one predictable form means nobody has to look the name up.

Blitz.js carried the idea into React. It is a framework that "brings back the simplicity of server rendered frameworks like Ruby on Rails", and its docs make the first layer of folders a "domain context" (`projects/`, `users/`), with `components/`, `hooks/`, `queries/` and `mutations/` inside each one. Areas that aren't a collection of one thing keep a singular name there too (`core/`, `auth/`, `billing/`), as `shared/` does here.

It also answers what Robert C. Martin calls screaming architecture: the top-level folders should say what the app is about, not which framework it is built with. A list of plural domains reads like the product's menu.

The code already uses the plural for every section in one place. `fragments/` has one directory per section, and all of them are plural: `accounts`, `assets`, `campaigns`, `events`, `individuals`, `lifecycles`, `segments`, `settings`, `sites`, `tests`, `workspaces`. The top-level domain directories mostly match, with four exceptions: `segment/`, `individual/`, `lifecycle/` and `event-analysis/`. So `fragments/segments/` renders pages from `segment/`, and `fragments/individuals/` from `individual/`.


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
		segment{s}-editor{s}/
		pages/
```

```text
src/main/js/
	shared/      # still universally named so in some cases should be fine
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

```text
src/main/js/
  individuals/
    util/     # Not plural but universally should be
```

## Open questions

- **Rename the four singular domains** (`segment/`, `individual/`, `lifecycle/`, `event-analysis/`), or apply the rule only to new ones? A rename touches every import from them, and `git log --follow` is needed to trace their history afterwards.
- **What is the plural of `event-analysis/`?** `event-analyses/`, or does the area become `events/` to match `fragments/events/`?
- **Where the evidence ends.** The rationale rests on `fragments/` and the majority of domains. Is there a decision or a PR where the team chose the plural that this page should cite?

## References

- Rails Guides, Action Controller Overview: [Controller Naming Convention](https://guides.rubyonrails.org/action_controller_overview.html#controller-naming-convention) ("Rails favors making the resource in the controller's name plural.")
- Rails Guides, Getting Started: [the products views](https://guides.rubyonrails.org/getting_started.html) (`app/views/products/index.html.erb`, `show.html.erb` in one plural directory)
- Rails Guides, Active Record Basics: [Naming Conventions](https://guides.rubyonrails.org/active_record_basics.html#naming-conventions) ("Rails will pluralize your model's class names to find the respective database table.")
- Rails Doctrine: [Convention over Configuration](https://rubyonrails.org/doctrine#convention-over-configuration)
- Blitz.js docs: [File Structure](https://blitzjs.com/docs/file-structure) ("First layer folders to be a "domain context", like `core/`, `projects/`, `users/`, `billing/`, etc.")
- Blitz.js: [Architecture RFC](https://github.com/blitz-js/blitz/blob/canary/rfc-docs/01-architecture.md) (Rails as the model; "Convention over Configuration" as a founding principle)
- Robert C. Martin: [Screaming Architecture](https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html) ("So what does the architecture of your application scream?")
- Drew Hoffer, convention stated in conversation, 2026-12-03
- `osb-faro-web/src/main/js` and `src/main/js/fragments` directory listings, LPD-106802 branch
