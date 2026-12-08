# Gherkin patterns

## Refactoring awkward scenarios

### Replace workflow setup with business context

Avoid:

```gherkin
Given I sign in as a consultant
And I open the new application page
And I complete the applicant form
And I submit the application
And I copy the application ID from the URL
And I sign out
And I sign in as a manager
And I assign the application to myself
```

Prefer:

```gherkin
Given a consultant-submitted application is assigned to me
```

Keep the full submission journey as separate critical-path coverage when it matters on its own.

### Remove incidental UI mechanics

Avoid:

```gherkin
When I click the Verifications tab
And I find the vocational verification box
Then the SSI element should contain "Yes"
```

Prefer:

```gherkin
When I review the application's Verifications tab
Then the vocational results should be
  | Result | Value |
  | SSI    | Yes   |
```

Name the UI surface when display on that surface is the requirement.

### Split unrelated behavior

Split a scenario that proves several independent outcomes, needs a run-on title, or has unrelated `When`/`Then` phases, and a step that holds several events, such as “When I submit and approve and reopen…”. Don't split only to reach 3–5 steps.

## State transitions

Use separate scenarios when each state is its own requirement:

```gherkin
Scenario: Results are unavailable before a partner response
  When I review the application's Verifications tab
  Then the vocational results are not available

Scenario: Imported results are displayed
  Given the partner reported qualifying vocational results
  When I review the application's Verifications tab
  Then the reported vocational results are displayed
```

Use one scenario with several imports to prove freshness or replacement:

```gherkin
Scenario: The newest partner result replaces an earlier result
  Given the partner reported these vocational results
    | Result | Value |
    | SSI    | No    |
  When the partner reports these newer vocational results
    | Result | Value |
    | SSI    | Yes   |
  Then the application's Verifications tab displays the newer results
```

Don't add a new `Given` halfway through to reset narrative tense.

## Tables and outlines

A Data Table, as above, when the rows describe one input or state. A Scenario Outline, when each row runs as its own example:

```gherkin
Scenario Outline: Vocational results are visible in enabled states
  Given the application belongs to <state>
  When I review the application's Verifications tab
  Then SSI and Ticket to Work results are displayed

Examples:
  | state   |
  | Arizona |
  | Kansas  |
```

Don't turn the fields of one composite UI state into an outline to enumerate assertions.

## Backgrounds and rules

```gherkin
Background:
  Given a consultant-submitted application is assigned to me
```

A `Background` never holds state a reader needs to follow a scenario, or the behavior under test. When groups of scenarios need different shared context, give each a `Rule` with its own `Background`, or split the feature.

Name a `Rule` as a policy statement:

```gherkin
Rule: Enabled states display the latest partner result
```

## E2E boundaries

- Build setup through the authorized user flow when that flow must be covered, never through a database backdoor that bypasses the behavior or seam the test promises to cover.
- Share an expensive setup across several assertions only when they form one coherent business example. Don't merge scenarios just to cut their count.

## Tags

Reqnroll turns tags into test categories, and a scenario inherits its feature's and rule's tags. Follow the repository's existing tags before adding one.

Put several tags on one scenario when the same rule and bindings apply under each configuration. Use an outline when the state is scenario data, not runner configuration.
