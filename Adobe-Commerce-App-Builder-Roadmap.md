Improve the experience of developing Adobe Commerce App Builder integrations in JetBrains IDEs.

## Problems to address

| Developer problem | Desired outcome |
| --- | --- |
| Understanding how events, action configuration, and handler code connect requires searching across files. | Navigate directly from an event or webhook to the action and code that handle it. |
| Broken references and missing configuration can take time to locate. | Identify the affected configuration and understand what needs fixing while editing. |
| It is difficult to determine why an event does not reach its handler. | Follow the integration flow and narrow down where the failure occurs. |
| Commerce environments and versions can support different capabilities. | Understand whether an integration is compatible with its target environment. |
| Reproducing payload and webhook failures involves several tools and manual steps. | Reproduce failures and verify integration behavior from the IDE. |
| Gaps in test coverage and inconsistent code quality make regressions harder to prevent. | Make Java and Kotlin coverage visible in CI, reach at least 95%, and enforce code-quality checks. |

## Proposed priorities

- [ ] **First: Understand integration connections.** Navigation between events, webhooks, actions, and handler code.
- [ ] **Next: Catch configuration mistakes earlier.** Clear feedback for broken references and incompatible configuration.
- [ ] **Next: Make troubleshooting easier.** Help developers trace event handling and understand environment differences.
- [ ] **Later: Simplify testing.** Make integration failures easier to reproduce and verify.
- [ ] **Engineering quality: Coverage and CI visibility.** Collect coverage across Java and Kotlin and all test types, publish reports and badges, reach at least 95% coverage, and improve code quality.

Priorities are exploratory and will be refined through developer feedback.

## Coverage and code-quality acceptance criteria

- Collect and merge production-code coverage from unit, IDE/platform integration, MCP end-to-end, and UI tests, including plugin code executed inside IDE processes.
- Publish combined and separate Java/Kotlin reports in CI, with coverage badges linked to the reports. Merge execution data rather than averaging test-suite percentages.
- Reach at least **95% line coverage for Java, Kotlin, and the combined production codebase**; report branch coverage alongside it. Keep exclusions limited to documented generated or third-party code.
- Add meaningful regression, failure-path, and boundary-case tests, and refactor complex or duplicated code to improve maintainability.
- Enforce the coverage target and code-quality checks in CI once the baseline reaches the target, and prevent subsequent regressions. Missing test-suite coverage must be visible rather than silently treated as complete.

## Supporting evidence

- [Action input confusion](https://github.com/adobe/commerce-integration-starter-kit/issues/33): a historical report, now closed, illustrates the difficulty of understanding where action parameters originate.
- [Events not reaching a handler](https://experienceleaguecommunities.adobe.com/built-by-developers-207/event-from-adobe-commerce-does-not-show-up-in-developer-console-146366): a developer describes difficulty tracing delivery between Commerce and App Builder.
- [Commerce environment differences](https://github.com/adobe/commerce-integration-starter-kit/issues/69): a historical SaaS/PaaS incompatibility report illustrates the need for environment-aware guidance; it does not establish current endpoint availability.
- [Adobe's debugging workflow](https://developer.adobe.com/commerce/extensibility/events/tutorial/debugging): documents the setup, payload invocation, and log inspection steps involved in troubleshooting.
