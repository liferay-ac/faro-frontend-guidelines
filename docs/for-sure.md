---
title: "For Sure: What the Sources Already Settle"
author: Drew Hoffer
date: 2026-12-03
tags: Testing, Accessibility, React
ai_drafted: true
description: The parts of our proposed rules that a library's docs, a spec or the language itself already decides, so we can agree on them now and argue about the rest later.
revisions:
  - date: 2026-12-03
    by: AI (Claude)
    change: "Drafted from the proposed rules, keeping only what an outside source settles and leaving out every point that has an open question"
  - date: 2026-12-03
    by: AI (Claude)
    change: "Added a section for conventions the code already follows, starting with kebab-case directories, from Drew Hoffer"
---

Every proposed rule mixes two kinds of statement: things a library's docs, a spec or the language already decide, and things the team still has to choose. This page lists only the first kind, plus the few conventions the code already follows everywhere. Each line names the source that settles it and the proposed rule it comes from, so it can be checked in a minute. Anything a rule lists under Open questions is left out.

## Testing

### Finding elements

- **Query the way a user finds things: `getByRole` with a `name`, then `getByLabelText`, then `getByText`.** `querySelector`, `.closest()` and `*ByTestId` come after those, not before. Source: [Testing Library, query priority](https://testing-library.com/docs/queries/about#priority). From `test-query-by-role-not-dom-lookups`.
- **Narrow to part of the page with `within(...)`**, not with a selector. Source: [Testing Library, `within`](https://testing-library.com/docs/dom-testing-library/api-within). From `test-query-by-role-not-dom-lookups`.

### Presence, absence and waiting

- **Presence is `getBy*` + `toBeInTheDocument()`; absence is `queryBy*` + `not.toBeInTheDocument()`.** `getBy*` throws when nothing matches, and `queryBy*` returns `null`, which is the one case it exists for. Sources: [Testing Library, types of queries](https://testing-library.com/docs/queries/about#types-of-queries), [`prefer-presence-queries`](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/prefer-presence-queries.md). From `test-presence-getby-in-document`.
- **Never `toBeTruthy()` or `toBeDefined()` on a query result.** An empty `queryAllBy*` array is truthy, and an un-awaited `findBy*` is a Promise, which is truthy. Source: JavaScript truthiness; [`prefer-in-document`](https://github.com/testing-library/eslint-plugin-jest-dom/blob/main/docs/rules/prefer-in-document.md). From `test-presence-getby-in-document` and `test-assertions-must-be-able-to-fail`.
- **To wait for an element, `await findBy*`, not `waitFor(() => getBy*(...))`.** `findBy*` is that combination already. Sources: [Testing Library, async methods](https://testing-library.com/docs/dom-testing-library/api-async), [`prefer-find-by`](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/prefer-find-by.md). From `test-findby-not-waitfor-getby`.
- **A matcher has to be called.** `expect(x).toBeTruthy;` without `()` asserts nothing. Source: [`jest/valid-expect`](https://github.com/jest-community/eslint-plugin-jest/blob/main/docs/rules/valid-expect.md). From `test-assertions-must-be-able-to-fail`.

### State

- **Assert a control's state through its attribute or the jest-dom matcher built on it, not a class** like `active`, `disabled` or `hide`: `aria-selected`, `aria-current`, `aria-pressed`, `aria-expanded`, `toBeDisabled()`, `toBeRequired()`, `toBeInvalid()`, `toBeVisible()`. Sources: [Testing Library, guiding principles](https://testing-library.com/docs/guiding-principles), [jest-dom](https://github.com/testing-library/jest-dom). From `test-aria-state-not-classes`.
- **`toBeDisabled()` never passes for a link.** It reads only the `disabled` attribute of form elements and ignores `aria-disabled`, so a disabled link is `toHaveAttribute('aria-disabled', 'true')`, and `not.toBeDisabled()` on a link always passes. Source: [jest-dom, `toBeDisabled`](https://github.com/testing-library/jest-dom#tobedisabled). From `test-aria-state-not-classes`.

### What Testing Library already does

- **No `cleanup()` and no `afterEach(cleanup)` in test files.** It runs after every test on its own. Source: [React Testing Library, `cleanup`](https://testing-library.com/docs/react-testing-library/api#cleanup). From `test-no-manual-cleanup-or-needless-act`.
- **No `act()` around `render`, `fireEvent`, `waitFor` or `findBy*`.** Testing Library wraps them already. Source: [Common mistakes with React Testing Library](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library#wrapping-things-in-act-unnecessarily). From `test-no-manual-cleanup-or-needless-act`.

### Mocks, props and run order

- **Replace a module's export with `jest.mock(path, factory)`; for a partial mock, spread `jest.requireActual(path)`.** Don't assign to an imported binding. Sources: [Jest, `jest.mock`](https://jestjs.io/docs/jest-object#jestmockmodulename-factory-options), [Jest, `jest.requireActual`](https://jestjs.io/docs/jest-object#jestrequireactualmodulename), [ESLint, `no-import-assign`](https://eslint.org/docs/latest/rules/no-import-assign). From `test-mock-modules-not-exports`.
- **Pass a component only props it declares.** A misspelled or removed prop does nothing, so the test checks less than its name says. Source: [TypeScript, JSX attribute type checking](https://www.typescriptlang.org/docs/handbook/jsx.html#attribute-type-checking). From `test-pass-only-accepted-props`.
- **Each test sets up its own state and undoes any global it changes.** It never depends on what an earlier test rendered, mocked or changed. Source: [Jest, setup and teardown](https://jestjs.io/docs/setup-teardown). From `test-deterministic`.
- **Compare dates by their instant (`toISOString()`, `getTime()`), not their printed form.** `toString()` depends on the machine's time zone. Source: [MDN, `Date.prototype.toString`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toString). From `test-deterministic`.
- **No `.only`, `fit` or `fdescribe` in a commit.** A focused test silently skips every other test in its file. Source: [`jest/no-focused-tests`](https://github.com/jest-community/eslint-plugin-jest/blob/main/docs/rules/no-focused-tests.md). From `test-no-skipped-or-focused-tests`.

## Accessibility

- **Every interactive control has an accessible name.** When it shows text, that text is its name; an icon-only button gets an `aria-label`; a `<label htmlFor>` points at an id the control really renders. Sources: [WAI-ARIA APG, button](https://www.w3.org/WAI/ARIA/apg/patterns/button/), [WCAG 2.2, Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html). From `a11y-controls-have-a-name-and-state`.
- **A button that shows or hides content sets `aria-expanded`; a two-state toggle sets `aria-pressed`.** They aren't interchangeable. Sources: [APG, disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/), [APG, button](https://www.w3.org/WAI/ARIA/apg/patterns/button/). From `a11y-controls-have-a-name-and-state`.
- **Hidden content carries the `hidden` attribute**, not only a class. Source: [MDN, `hidden`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/hidden). From `a11y-controls-have-a-name-and-state`.
- **`aria-disabled` only announces the state.** The code must also stop the action. Source: [MDN, `aria-disabled`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled). From `a11y-controls-have-a-name-and-state`.
- **Never remove the focus outline without a visible replacement.** Source: [WCAG 2.2, 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html). From `a11y-visible-focus`.

## Components

- **Never declare a component inside another component's body.** React sees a new component type on every render, so it remounts the child and loses its state. Sources: [React, nesting and organizing components](https://react.dev/learn/your-first-component#nesting-and-organizing-components), [`react/no-unstable-nested-components`](https://github.com/jsx-eslint/eslint-plugin-react/blob/master/docs/rules/no-unstable-nested-components.md). From `component-one-per-file`.

## Conventions the code already follows

These aren't settled by an outside source; the code is the evidence. Each holds across all of `osb-faro-web/src/main/js` today.

- **Directories are kebab case**: `3rd-party-connector`, `data-sources`, `event-analysis`. The only exceptions are names that come from tools: Jest's `__tests__`, `__mocks__` and `__snapshots__`, and mock folders named after scoped npm packages (`@liferay`, `@react-dnd`). Files are named differently, after what they export (`ConnectorAuth.tsx`, `useCampaign.ts`), so this is about directories only. Checked by listing every directory name under `src/main/js` on 2026-12-03.

## Left out on purpose

These are team choices, not facts a source decides, so they stay in their proposed rules: one component per file, hooks returning objects, one query or mutation per file, the shared `test/render`, what `test/setup.js` may hold, the Language rules (case-insensitive matching, Title Case with verbs), deleting styling-class assertions, the console allowlist, skipped tests, plural domain directories (`dir-plural-domains`: four domains are still singular), and how many assertions belong inside a `waitFor`.
