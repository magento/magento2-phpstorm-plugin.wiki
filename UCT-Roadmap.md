Help developers plan Magento upgrades with compatibility findings they can trust, a clear understanding of what was checked, and less manual investigation.

The original assessment of eight UCT-related issues dates from 17 October 2026. Since then, [#1219](https://github.com/magento/magento2-phpstorm-plugin/issues/1219) and [#1039](https://github.com/magento/magento2-phpstorm-plugin/issues/1039) have been addressed in 2026.3.5, and [#1220](https://github.com/magento/magento2-phpstorm-plugin/issues/1220) was closed after unsuccessful reproduction on current code. The priorities below are a proposed assessment, not GitHub priority labels or release commitments.

## Importance assessment

Prioritize problems that undermine scan availability or confidence before expanding checks. Consider developer impact, evidence, workarounds, and dependencies. Age alone does not establish that a defect still exists.

**P1 — first:** trustworthy results and a usable analysis workflow. **P2 — next:** broader practical coverage. **P3 — research:** extensions needing concrete examples and scope validation.

| Priority | Issue | Why it matters | Evidence and next decision |
| --- | --- | --- | --- |
| Delivered; coverage audit ongoing | [#1219 — Target-version inspection data](https://github.com/magento/magento2-phpstorm-plugin/issues/1219) | Developers need data for the target release. | 2026.3.5 identifies unavailable compatibility data and allows preparation of missing current and target releases. Continue auditing coverage of each check: preparing a release does not prove every check supports it. |
| P1 | [#1246 — Non-API class findings](https://github.com/magento/magento2-phpstorm-plugin/issues/1246) | Poorly explained findings can obscure upgrade problems. | Recheck scope, target data, and API status; distinguish genuine non-API risk from confirmed incompatibility. The narrower interface-method change in #2770 does not complete this issue. |
| Closed; not reproduced | [#1220 — Inspection exception during method resolution](https://github.com/magento/magento2-phpstorm-plugin/issues/1220) | An inspection failure can interrupt analysis. | [Closed as not planned](https://github.com/magento/magento2-phpstorm-plugin/issues/1220#issuecomment-6656163380) after Linux and Windows attempts on current code with PhpStorm 2026.2.4 did not reproduce it. The original Windows 10/WSL environment and cached index state were not recreated; no specific fix is established. |
| P1 | [#1101 — Missing live findings in vendor templates](https://github.com/magento/magento2-phpstorm-plugin/issues/1101) | A report finding may have no corresponding editor warning. | PHTML worked in `app/code` and `app/design`; vendor modules were suspected. Reproduce that scope difference. The Reader Mode fix for writable project files does not establish completion. |
| Delivered | [#1039 — Exclude multiple folders](https://github.com/magento/magento2-phpstorm-plugin/issues/1039) | Developers need focused scans. | 2026.3.5 added UCT **Exclude Paths** for the built-in report, editor inspections, and MCP analysis. These scan exclusions are separate from [IDE indexing exclusions](Project-configuration-and-indexing). |
| P2, high potential impact | [#1042 — Changed method and constructor arguments](https://github.com/magento/magento2-phpstorm-plugin/issues/1042) | Argument changes can break customizations after an upgrade. | Establish real version-pair cases and distinguish target-version checks from PhpStorm inspections. Requires reliable target data. |
| P3 | [#1040 — GraphQL schema compatibility](https://github.com/magento/magento2-phpstorm-plugin/issues/1040) | Schema changes can affect custom APIs and storefronts. | Define upgrade-specific failures and compare existing GraphQL validation before implementation. |
| P3 | [#1041 — GraphQL calls from JavaScript](https://github.com/magento/magento2-phpstorm-plugin/issues/1041) | Storefront requests may become incompatible with a target schema. | Validate queries, fragments, source locations, and dynamic-query limitations. Depends on target schema and #1040 scope. |

P1 indicates importance, not a claim of a currently confirmed defect. Reproduction may move an issue to maintenance, documentation, upstream follow-up, or closure review. No evidence reviewed establishes an emergency P0 issue.

## First: establish a trustworthy baseline

- [ ] Reproduce remaining historical reports on supported IDE/plugin versions and record project setup, analysis mode, versions, and scope.
- [ ] Audit which target versions and checks have usable compatibility data; distinguish unavailable or incomplete analysis from a clean result. Data preparation for #1219 was delivered in 2026.3.5; the broader audit remains.
- [ ] Review non-API examples and explain whether findings represent unsupported API usage, deprecation, removal, or another compatibility risk. Correct inaccurate findings without suppressing legitimate warnings. #1246
- [ ] Make findings consistent for explicitly included third-party PHTML templates across live and batch workflows, or explain differences in scope or capability. #1101

**Acceptance:** known examples produce expected findings, unsupported analysis is explicit, and developers understand why a file or target was not checked. Confirmed defects have regression cases; resolved historical reports have closure evidence.

## Next: make upgrade checks focused and more complete

- [ ] Validate method and constructor compatibility against the chosen target using real upgrade examples: changed argument types, required argument counts, and ordering where relevant. Report the affected call or declaration clearly. #1042
- [ ] Test breaking and compatible changes to avoid misleading warnings.
- [ ] Maintain and verify delivered UCT scan exclusions across supported analysis modes. #1039

**Acceptance:** exclusions reliably omit intended files without hiding remaining scope; signature checks detect demonstrated breakages while keeping valid customizations clear of false alarms.

## Later: validate GraphQL upgrade workflows

- [ ] Collect schema-change examples and identify gaps versus existing GraphQL assistance. #1040
- [ ] Prototype schema compatibility before extending validation to JavaScript queries and fragments. #1040, #1041
- [ ] Show findings at useful locations and identify dynamic requests or missing schema information that cannot be evaluated. #1041
- [ ] Proceed only when representative storefront workflows demonstrate a benefit beyond existing validation.

**Acceptance:** a known breaking schema change is explained at the affected location, compatible requests remain valid, and unresolved dynamic behavior is not presented as checked successfully.

## Preserve improvements already delivered

- [2026.3.3](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.3): [#2512](https://github.com/magento/magento2-phpstorm-plugin/issues/2512) is closed as completed; a PHP memory-limit override was added. Compatibility analysis through MCP includes target discovery and background scans.
- [2026.3.5](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.5): missing current and target release data can be prepared; unavailable data is identified. UCT **Exclude Paths** applies to built-in reports, editor inspections and MCP analysis, with an MCP override. Enabling UCT also enables its inspections in the project profile; editor inspections use the same configured data and produce no stale results when data is missing. Real classes and members ending in `Factory` are checked as themselves ([#2756](https://github.com/magento/magento2-phpstorm-plugin/issues/2756)).
- [2026.3.6](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6): [#2769](https://github.com/magento/magento2-phpstorm-plugin/issues/2769) fixes release-data preparation during indexing and resolves inherited deprecation from parents in the same release, independent of classes in the open project. [#2770](https://github.com/magento/magento2-phpstorm-plugin/issues/2770) reports a call to a method absent from the receiver interface once as a called non-interface method, instead of a non-API finding for every implementation.

Keep these improvements covered by regression checks. Future UCT improvements should keep equivalent supported checks understandable across IDE and MCP workflows.

## Scope and delivery

The plugin's built-in inspections and externally executed Adobe UCT are distinct analysis paths. Confirm which path each report concerns and document capabilities and limitations separately; do not promise identical findings from different analyzers.

Deliver in small, issue-linked increments with reproducible before/after examples, regression coverage, and user documentation. Reassess priorities as evidence changes. This roadmap contains no delivery-date or effort commitments.

[Current changelog](What's-new) · [2026.3.3 release](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.3) · [All future work](Future-work)
