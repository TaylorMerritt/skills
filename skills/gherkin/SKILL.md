---
name: gherkin
description: "Use when writing or reviewing Gherkin: acceptance criteria, or .feature files for Cucumber, Reqnroll, SpecFlow and similar BDD suites."
---

Write each scenario as a concrete example of one business rule, not a transcript of test automation. An acceptance criterion and the `.feature` scenario that proves it read alike. For criteria, skip what concerns step definitions, page objects and runners.

## Start from the behavior

1. Read the feature and its step definitions, page objects, test support and the repository's testing guidance.
2. State the rule, actor, starting state, event and observable outcome as one plain sentence. If it is compound, split the scenario.
3. Keep the required test seam: observe a UI requirement through the UI, even when setup is a business-level step.
4. Reuse the project's existing vocabulary and step phrasing, not synonyms.

## Shape each example

Aim for 3–5 steps:

- `Given` sets up state, without user interactions or navigation unless they are the behavior under test.
- `Then` asserts an outcome visible outside the implementation: UI state, response, message or persisted business result.
- `And` and `But` continue the preceding phase; don't use them to hide unrelated actions or assertions.

Split repeated `Given`/`When`/`Then` cycles into separate examples, unless the transition itself is the rule; then keep it together and name the scenario for that rule.

Write declarative steps:

```gherkin
Given a submitted application is assigned to me
When the partner reports these verification results
Then the application's Verifications tab displays those results
```

Keep mechanics (selectors, URL parsing, sign-in, spreadsheet construction, control-level assertions) in step definitions, fixtures and page objects, but never business events such as submitting an application or importing partner results.

## Choose the right Gherkin construct

- `Background`: only short, incidental context every scenario shares. Collapse a long setup into a business-level step rather than moving it in unchanged.
- `Rule`: groups the examples of one named business rule, when a feature holds several.
- Data Table: when one action or assertion takes a cohesive set of fields or values.
- Scenario Outline: when each row is a distinct variant that deserves its own result.
- Tags: only for selection, configuration, ownership or reporting.

Read [references/patterns.md](references/patterns.md) for refactoring patterns and an example of each construct.

## Preserve executable quality

- Keep scenarios independent of execution order and of state another scenario leaves.
- Make expected values traceable to the action or fixture that supplied them.
- Assert the smallest complete observable result, not internal calls, database rows or implementation structure, unless that boundary is the behavior under test.
- Prefer one assertion table to repeated steps when the fields form one page or domain state.
- Make steps reusable by business meaning, not by vagueness.
- Expand an unfamiliar acronym once in feature prose; keep established domain and UI labels as they are.
- Keep capitalization and terms consistent across prose, tables, steps and UI assertions.

## Review before editing step code

Classify the awkwardness first:

- **Wording problem:** rewrite the step in domain language, reusing or safely adapting its binding.
- **Scenario-shape problem:** split or regroup examples without changing product behavior.
- **Setup problem:** add a business-level setup step backed by existing public flows or test support.
- **Missing behavior:** add a scenario and implement only the bindings and page-object capabilities it needs.

Don't rewrite step definitions broadly just to improve prose. Search for every use of a binding before changing a shared expression.
