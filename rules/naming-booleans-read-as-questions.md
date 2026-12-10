---
title: "Name booleans as positive questions: isX, hasX, canX"
status: proposed
category: Naming
description: "Boolean variables and props start with is, has, can or should and read as a yes/no question; never as a negative (isNotX) or a bare adjective (connected)."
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
    change: "Drafted the page from Clean Code, the JavaBeans and Ruby conventions and the osb-faro-web code"
  - date: 2026-12-10
    by: Drew Hoffer
    change: "Reviewed and approved the draft"
---

## Description

A boolean variable, prop, state value or function that returns a boolean is named as a question the value answers with yes or no:

- `is` for what something is or what state it is in: `isConnected`, `isEditing`, `isLoading`
- `has` for what something owns or contains: `hasError`, `hasChildren`
- `can` for what is allowed: `canEdit`, `canDelete`
- `should` for a decision the code makes: `shouldShowBanner`

The question is asked in the positive. A name never carries `not` or `no`: use `isDisabled` or `isEnabled`, never `isNotEnabled`, and negate at the call site with `!`.

### What is left alone

- **Names a library gives us.** Formik's `touched` and `dirty`, Apollo's `loading`, and Clay props like `active` or `disabled` keep the library's name. Rename only when the value is copied into our own variable or prop.
- **HTML and ARIA attributes** (`disabled`, `checked`, `hidden`, `aria-expanded`) keep their standard names.
- **Existing code.** The rule applies to new names and to names in code you are already changing. It doesn't ask for a sweep.

## Rationale

`if (connected)` could be a flag, a connection object or a timestamp; `if (isConnected)` can only be a yes/no answer. The prefix tells the reader the type and turns the condition into a sentence.

Robert C. Martin's *Clean Code* asks for this twice. In "Meaningful Names" he has predicates take the `is` prefix of the JavaBeans standard, and in "Smells and Heuristics" (G29, "Avoid Negative Conditionals") he argues that negatives are harder to read than positives and should be expressed as positives when possible. A negative name makes that unavoidable: `!isNotConnected` is a double negative the reader has to undo in their head.

The same idea runs through other languages. JavaBeans names a boolean property's getter `isRunning()` instead of `getRunning()`. Ruby ends a boolean method with `?` (`empty?`, `include?`), and Rails gives every model attribute a matching `archived?` method. JavaScript can't put `?` in a name, so `is`, `has` and `can` do that job.

osb-faro-web mostly doesn't do this yet: of the typed boolean props and fields under `src/main/js`, 35 use a prefix and 690 don't (`loading`, `active`, `ldpEnabled`, `authorized`, `empty`, `sequential`). Some of those are library names and are left alone; the rest are why new code should pick one form. (Counted with `grep` for `: boolean` declarations in `.ts` and `.tsx`, 2026-12-10.)

## Examples

### ✅ Good

```tsx
type Props = {
	canEdit: boolean;
	isConnected: boolean;
};

const hasError = errors.length > 0;

{!isConnected && <ConnectButton />}
```

```tsx
const [isEditing, setIsEditing] = useState(false);
```

### 🚫 Bad

```tsx
type Props = {
	connected: boolean;
	editable: boolean;
};
```

```tsx
const isNotConnected = status !== 'connected';

{!isNotConnected && <DisconnectButton />}
```

```tsx
const [editing, setEditing] = useState(false);
```

## Open questions

- **Props that mirror a Clay or HTML prop.** A wrapper around a Clay button has a `disabled` prop: keep `disabled` so it matches what it passes down, or rename it to `isDisabled`?
- **Lint.** `@typescript-eslint/naming-convention` can require a prefix on boolean-typed names. That needs type information, and the lint setup has the problems written up in LPD-117393. Code review only for now?

## References

- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship* (Prentice Hall, 2008): ch. 2 "Meaningful Names", "Method Names"; ch. 17 "Smells and Heuristics", G29 "Avoid Negative Conditionals"
- Oracle, The Java Tutorials: [JavaBeans Properties](https://docs.oracle.com/javase/tutorial/javabeans/writing/properties.html) ("A special case for boolean properties allows the accessor method to be defined using is instead of get.")
- Ruby Style Guide: [Predicate Methods Suffix](https://rubystyle.guide/#bool-methods-qmark) ("The names of predicate methods (methods that return a boolean value) should end in a question mark")
- Rails API: [ActiveRecord::AttributeMethods::Query](https://api.rubyonrails.org/classes/ActiveRecord/AttributeMethods/Query.html) (`attribute?` query methods)
- ESLint: [`no-negated-condition`](https://eslint.org/docs/v9.x/rules/no-negated-condition)
- typescript-eslint: [`naming-convention`](https://typescript-eslint.io/rules/naming-convention/) (can require a prefix on boolean-typed names)
