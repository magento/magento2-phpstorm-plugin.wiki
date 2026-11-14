Make AI-assisted Magento development more dependable and useful. Build on the existing MCP capabilities by improving the workflows developers already use and extending them when research demonstrates an unmet need.

Success means developers complete real tasks with fewer errors, less manual investigation, and less rework. The number of MCP tools is not a success measure.

## Delivered in 2026.3.6

- [#2774](https://github.com/magento/magento2-phpstorm-plugin/issues/2774): Configure the Magento project root and integration through MCP, with read-only status, validation and Settings synchronization. See [Project configuration and indexing](Project-configuration-and-indexing).
- [#2775](https://github.com/magento/magento2-phpstorm-plugin/issues/2775): Preview and manage default-enabled IDE indexing exclusions through Settings or MCP. These are distinct from UCT scan exclusions. See [Project configuration and indexing](Project-configuration-and-indexing).
- [#2777](https://github.com/magento/magento2-phpstorm-plugin/issues/2777): Discover DDEV CLI execution details and container-installed Magerun for AI-assisted workflows. See [MCP](MCP).
- [#2791](https://github.com/magento/magento2-phpstorm-plugin/issues/2791): `magento_inspect` and `magento_scaffold` accept help calls without unrelated mode parameters. See [MCP](MCP).

Project settings configuration does not provide the planned Magento configuration-override analysis below. DDEV discovery does not complete environment-change diagnostics.

## 1. Support existing features and improve reliability

- [ ] Maintain existing MCP capabilities, assistant guidance, and documentation as the plugin, supported IDEs, and Magento environments evolve.
- [ ] Prioritize reproducible failures and recurring friction in current workflows before expanding the tool set.
- [ ] Make results clear and actionable: developers and assistants should understand what was checked or changed, what remains incomplete, and how to recover from a failure.
- [ ] Add scoped, paginated, structured `magento_inspect` results: [#2776](https://github.com/magento/magento2-phpstorm-plugin/issues/2776).
- [ ] Verify complete developer workflows in representative projects, including failure and recovery paths. Successful tool invocation alone is not sufficient validation.
- [ ] Turn confirmed defects into regression coverage, and keep setup instructions and examples aligned with actual behavior.

**Desired outcome:** developers can depend on the existing features to complete their intended tasks consistently, with understandable limitations and fewer repeated attempts.

## 2. Continuously research real needs and deliver proven improvements

- [ ] Regularly review developer issues, support discussions, community feedback, and observed difficulties in real Magento development tasks.
- [ ] Record evidence for each candidate improvement: the affected workflow, a reproducible example or source, the current workaround, and the impact on the developer.
- [ ] Check whether existing IDE features, MCP tools, or better guidance already solve the problem before proposing a new capability.
- [ ] Prioritize by demonstrated impact, recurrence, and the value the plugin can add. Keep unvalidated ideas in research rather than treating them as delivery commitments.
- [ ] Prototype promising improvements and compare the resulting workflow with the current approach using representative tasks.
- [ ] Implement and document improvements when the evidence supports them; revise, defer, or drop proposals that do not provide meaningful benefit.
- [ ] Review shipped improvements against developer feedback and regression results, and use those findings to guide the next research cycle.

**Desired outcome:** each extension addresses a documented developer problem and has a concrete way to demonstrate that the workflow improved.

## Planned: Magento configuration and dependency analysis

**Status: planned research and implementation candidates; no release commitment.**

Extend Magento-specific analysis through shared IDE and MCP services. Reuse PhpStorm's inspections, quick fixes, call hierarchy, dependency inventory, and existing Magento navigation. These proposals add context and explanations beyond those capabilities.

### Explain configuration overrides

Answer: “Why is this preference, plugin, or observer overridden in this area?”

- [ ] Trace competing declarations, module enablement, ordering evidence, and area-specific overrides with source locations.
- [ ] Identify an effective winner only when merge rules and available inputs establish it; otherwise explain the ambiguity or missing coverage.
- [ ] Validate competing modules, global/area overrides, disabled declarations, and incomplete installations. Related: [duplicate XML declaration navigation #191](https://github.com/magento/magento2-phpstorm-plugin/issues/191).

### Explain frontend resolution

Answer: “Which template or JavaScript implementation applies for this area and theme, and why?”

- [ ] Reuse existing RequireJS, mixin, template, and component resolvers; expose candidates and the fallback/override chain through MCP.
- [ ] Require explicit area/theme context where needed and distinguish static resolution from runtime-dependent behavior.
- [ ] Validate parent/child themes, module overrides, aliases, mixins, and ambiguous or missing targets. Related: [template override navigation #1172](https://github.com/magento/magento2-phpstorm-plugin/issues/1172).

### Check Magento module dependency consistency

Later priority: connect Composer requirements, Magento module identities, `<sequence>` declarations, and enabled-module configuration.

- [ ] Explain missing required modules and sequencing cycles with the declaration paths that establish each finding.
- [ ] Keep package requirements distinct from ordering constraints; a sequence entry alone does not establish a required dependency. Report unknown enablement explicitly.
- [ ] Cover path repositories, disabled/missing modules, valid ordering, cycles, and partial checkouts. Keep checks read-only and share evidence with the environment-change diagnostics below.

**Acceptance across all three:** compare representative workflows with today's IDE tools, return bounded results with source evidence and coverage limits, and validate shared behavior in WebStorm without PHP and in PhpStorm. Keep PHP semantic analysis optional.

## Planned: environment-change diagnostics

**Status: proposal for research and future work; not an available feature or a release commitment.**

After switching Git branches or Magento projects, stale dependencies, database/schema or data-patch mismatches, and missing Cloud hotfixes can cause bugs that look like application-code defects. AI can spend substantial time investigating symptoms without establishing the cause. Developers need a reliable checklist addressed first.

**Proposed discovery workflow:** at the start of Magento bug investigation, the AI should call deterministic MCP diagnostic tools to check dependencies, database state, and Cloud-patch applicability before broad code investigation or speculative fixes. Record each check as **needed**, **not needed within checked scope**, **unknown/blocked**, or **not applicable**, with evidence, explanation, and the next useful step. A branch/project switch is context, not proof of a required repair. Blocked checks must be disclosed; unrelated investigation can continue without claiming the environment is healthy. The same checklist should be available directly in the IDE.

AI would explain findings; version-aware rules would decide them. Neither AI guesses nor error wording alone would authorize repairs.

### Checklist: establish the cause before suggesting a fix

| Developer question | Detectable signals and decision |
| --- | --- |
| Is `composer install` needed? | Compare `composer.json`/`composer.lock` with installed package versions/references, paths, and autoloader presence in the configured vendor directory. Missing or mismatched locked dependencies support an install suggestion. Respect dev/no-dev mode, platform requirements, path repositories, and local vendor changes. Timestamps or lock-file formatting alone are insufficient. Missing/inconsistent lock files or wrong PHP/extensions are separate blockers; never silently substitute `composer update`. |
| Is `bin/magento setup:upgrade` needed? | Inspect enabled modules (`app/etc/config.php`), module versions, `db_schema.xml`, and schema/data patches. Use supported `bin/magento setup:db:status` against the confirmed runtime/database. Interpret output and exit code for the installed version: confirmed pending schema/data work supports upgrade; connection, bootstrap, or validator errors mean unknown, even if reported as upgrade-required. A database ahead of the code needs manual review, not an assumed downgrade via upgrade. |
| Are Cloud patch-application steps needed? | Inspect installed `magento/ece-tools`/`magento/magento-cloud-patches`, `.magento.app.yaml` hooks, `.magento.env.yaml` and effective `QUALITY_PATCHES`, project scripts, and `m2-hotfixes` hashes. Compare required/selected patches with supported patch status. Applicable missing patches support application; applied or unselected optional patches do not. Conflicts, removed/changed hotfixes, and indeterminate custom-patch status require review. |

**Verify the exact Cloud command against the project.** Adobe documents `php ./vendor/bin/ece-patches status` and `php ./vendor/bin/ece-patches apply`. Verify installed binaries, versions, command registration/help, and project workflow before suggesting them. `php ./vendor/bin/ece-tools patch` is a legacy/deprecated alternative only when verified in that installation. Never invent `ece-tools apply`. Build/deploy scenarios have broader effects than patch application. No matching Cloud workflow means not applicable; standalone patch tools require separate detection. [Adobe patch workflow](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) · [ECE command source](https://github.com/magento/ece-tools/blob/62f75c59ab909e923f25577da35a29a85461e4e3/src/Command/ApplyPatches.php).

### Safe discovery and developer control

- Begin with read-only file/configuration inspection without evaluating project PHP. Identify the actual project root, working tree including uncommitted changes, PHP/container, vendor directory, and database target. Invalidate evidence when relevant inputs or targets change; never reuse another project's result.
- Request consent before executing project commands, including diagnostic subprocesses. Candidate checks are `composer --no-plugins --no-scripts validate --check-lock` and, with a valid lock, `composer --no-plugins --no-scripts install --dry-run`, respecting supported flags and install mode. Disabled plugins can limit fidelity. Magento/Cloud status/help may bootstrap custom code or write logs/cache: use validated, constrained adapters and read-only database access where possible; otherwise report the limitation and stop that check. Repair commands are never probes. [Composer CLI](https://getcomposer.org/doc/03-cli.md).
- Before separate repair approval, show the exact command, working directory/runtime, redacted target, evidence, expected changes, and risks. Example: “Two locked packages differ from installed versions; install would restore this branch's dependencies.” Explain scripts/plugins, schema/data changes, or patched files as applicable; offer dismiss/copy/recheck and identify backup/recovery needs. No automatic repair on checkout or AI request.
- After an approved install, recheck patch/database state and follow the verified project workflow. Recheck after each action; stop on failure rather than chain speculative fixes. Keep credentials, raw `env.php`/`auth.json`, and database contents out of MCP/AI results.

**Scope and limitations:** initially local development with explicitly supported tool versions. Remote/production execution, automatic downgrades/reverts, and general cache, generated-code, indexing, service, or deployment repair are out of scope. Offline services, incomplete dependencies, ambiguous targets, and unsupported workflows yield unknown. A clean database status covers only its validators; recurring setup scripts and queue topology may need separate review. [Database status](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/database-status) · [Reported queue-topology gap](https://github.com/magento/magento2/issues/38225).

### Future acceptance criteria

- [ ] Bug-discovery scenarios invoke and address this checklist first; compare time to identify the cause and unnecessary commands with today's IDE/MCP workflow before committing to implementation.
- [ ] Identical inputs produce identical structured decisions and evidence with or without AI; explanations cannot expand approved actions.
- [ ] Cover stale/missing vendor files, dev/no-dev and path dependencies, pending schema/data patches, a database ahead of code, wrong/unavailable targets, current/legacy Cloud commands, missing/applied/conflicting hotfixes, and non-Cloud projects.
- [ ] Docs-only switches, equivalent lock data, and synchronized environments produce no repair suggestion. Failed, partial, stale, or unsupported checks never imply health or automatic repair.
- [ ] Verify read-only boundaries, secret redaction, cancellation, execution consent, target revalidation, and post-action rechecks; publish the tested version matrix and blind spots.

## Evidence required before committing to a new capability

| Question | Expected evidence |
| --- | --- |
| What task is difficult today, and for whom? | A specific developer workflow and a linked report, reproducible case, or documented observation. |
| Why is the current approach insufficient? | The existing workaround and its limitations, including a check of available IDE and MCP features. |
| What would improve for the developer? | An observable outcome such as fewer manual steps, fewer incorrect changes, more complete findings, or clearer recovery. |
| How will we know it works? | Representative before/after scenarios, acceptance criteria, and regression checks. |

A single well-documented high-impact problem can justify work; popularity alone is not the deciding factor. Research findings should distinguish confirmed behavior from assumptions and keep source dates and resolution status in view.

## Delivery principles

- Improve an existing tool or workflow when that solves the problem more clearly than adding another tool.
- Keep feature descriptions focused on developer outcomes and explain which environments are supported.
- Include validation, documentation, and ongoing maintenance in the definition of done.
- Keep priorities open to evidence. This roadmap does not preselect speculative features or promise a release date.

[Current MCP features and setup](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP) · [All future work](https://github.com/magento/magento2-phpstorm-plugin/wiki/Future-work)
