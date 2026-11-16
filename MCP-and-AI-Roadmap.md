Make AI-assisted Magento development more dependable and useful. Build on the existing MCP capabilities by improving the workflows developers already use and extending them when research demonstrates an unmet need.

Success means developers complete real tasks with fewer errors, less manual investigation, and less rework. The number of MCP tools is not a success measure.

## Delivered in 2026.3.6-p1

- Added `magento_intelligence` for session-specific tool discovery and `magento_skills` for status and explicit installation of bundled skills. The new `magento-magerun` skill joins `magento-inspect` and `magento-scaffold`. Existing customized skills are preserved by default. See the [MCP guide](MCP#bundled-agent-skills) and [release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6-p1).
- Improved discovery of project setup tools before Magento support and root configuration are ready, and allowed underscore-prefixed Magerun commands.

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

## Research: JetBrains Headless Code Engine adaptation

**Status: HCE integration partially demonstrated in a local proof of concept; adaptation candidates below are not released features or delivery commitments.**

Make the plugin's reusable Magento intelligence available to agents without an open desktop IDE. Reuse existing analysis services, indexes, fixtures, and capability contracts. PHP independence does not imply independence from JavaScript, XML, HTML, JSON, CSS, or other host services. Keep existing PhpStorm and WebStorm behavior intact. Code creation and manual generator migration are outside this track.

### Evidence and current runtime boundary

Local investigation on **2026-11-16** used **IntelliJ Language Server by JetBrains**, package `intellij-server` 2027.1, build **ILS-271.2085.0**, on macOS ARM64. The public HCE-related distribution came from the [official JetBrains client bundle manifest](https://github.com/JetBrains/intellij-lsp.nvim/blob/0409b0a229b145525d724c08a541ac0f0d2d4433/lua/intellij-lsp/server_bundles.lua), using its [JetBrains download](https://download.jetbrains.com/language-server/intellij-server/271.2085.0/intellij-server-271.2085.0-aarch64.sit). This does not establish identity with Netflix's pilot distribution or general third-party plugin compatibility. The [product documentation](https://www.jetbrains.com/help/intellij-vscode/About-instance.html) describes the Java/Kotlin editor integration; the public [MCP authoring guide](https://github.com/JetBrains/intellij-community/blob/1794e8932f372480be86de1cd91e56bf18f8dbc3/plugins/mcp-server/README.md) describes the IntelliJ toolset API, not an HCE support guarantee.

| Observed in the actual HCE runtime | Scope of evidence |
| --- | --- |
| Custom plugin and MCP tool execution | Background launch, real LSP initialization, discovery of 26 tool schemas including three custom tools, and tool calls reporting `headless=true`, `testMode=false`. The experimental MCP dependency needed the observed plugin ID `org.jetbrains.ls.plugin.mcp`; the legacy `com.intellij.mcpServer` dependency was excluded. |
| Existing Magento DI and observer services | Type/plugin XML declarations and observer declarations returned the expected entities and source paths from the repository fixture. Individual preference, virtual-type, and argument lookup branches were not separately exercised. |
| Live update and shutdown | Editing copied `events.xml` on disk changed the next observer result in the same process; readiness barriers completed and shutdown exited 0. The final harness passed 10 checks covering positive results and explicit limitations. |
| Configuration and readiness | Per-call integration/root configuration worked. Settings did not persist into the next request. A ready state was observed; a controlled incomplete-indexing transition was not demonstrated. |
| Module and layout queries | Explicit failures: key enumeration requires an `IndexConfiguration.keyEnumerableIndexes` opt-in. Its supported configuration mechanism remains unresolved. Layout indexing also encountered mock files with no parent. |
| Inspection execution | The custom XML annotator was registered but did not execute. Native XML syntax diagnostics worked; native `get_file_problems` failed because `DaemonCodeAnalyzer` was unavailable. |
| Missing semantic services | PHP PSI/indexing and JavaScript PSI were absent. `plugins_for_method` explicitly reported the unavailable PHP provider. The full plugin also has mandatory dependencies absent from the bundle. |

The tested plugin source was commit `a0ee50514117b215b23b1823d71ea77cee1ea1c8`, version `2026.3.7`. The proof of concept used a small source allowlist and thin host adapter, without changing production descriptors or duplicating Magento indexes. Its harness and raw evidence remain local pending review/publication. Separately, **headless PhpStorm PS-263.7307.215** passed five focused real MCP HTTP tests and seven focused service tests. Those results do not establish HCE compatibility. Standard HCE MCP HTTP transport was not demonstrated; the working transport was HCE's native LSP tool bridge.

### Candidate inventory: CLI environment and runtime workflows

These are candidates for adaptation, not capabilities tested in HCE. File/configuration discovery should remain distinct from metadata subprocesses and application operations.

| Feature family | Proposed HCE coverage and requirements |
| --- | --- |
| Magento project context | Root/status discovery, installation paths/type, and available metadata. Replace reliance on persistent desktop project settings with a supported HCE configuration lifecycle. |
| CLI wrappers | Discover Magento, PHP, Composer, Magerun, and environment scripts; preserve project boundaries, preferred/fallback wrappers, exact argument arrays, working directories, and failure explanations. |
| Docker Compose discovery | Locate the nearest in-project Compose configuration and retain existing wrapper priority; do not switch runtimes after a failure. |
| DDEV discovery | Parse configuration and ordered overrides; expose project/runtime versions, host/container paths, working directories, and execution prefix with source evidence. |
| Magerun metadata | Installation/version status, searchable paginated command catalog, exact command help, metadata caching/refresh, and native stdio MCP configuration generation with filters. Adapt process and cache lifetime to HCE. Configuration generation does not start or connect a server. |
| Runtime workflow guidance | Reuse the Magerun skill for installation diagnostics, module status, runtime DI/observers, store configuration/scopes, database/EAV investigation, cron definitions/history, indexer status, and focused application-console investigation. Requires the selected installation and its PHP/container/database environment. |
| Application command execution | A separate adapter if a demonstrated workflow needs it. Existing MCP discovery/metadata tools do not provide a general application-command executor. Preserve timeouts, cancellation, output bounds, target identity, and the distinction between inspection and requested operations. |
| Runtime failures | Explicit unavailable executable/container/service, unsupported wrapper, timeout, cancellation, and stale metadata states. HCE language support does not supply a PHP runtime or a live Magento environment. |

### Candidate inventory: skills and agent discovery

- [ ] Adapt `magento_intelligence`, per-tool schemas, and the `magento_inspect` help → schema → query workflow; advertise only capabilities the actual host supports.
- [ ] Adapt skill catalog/status, selected installation into project/agents/Codex/Claude folders, customized-copy preservation, and instruction links without automatically editing `AGENTS.md`.
- [ ] Update `magento-inspect` and `magento-magerun` guidance for the available HCE tools and runtime. Delivering skill files does not supply missing analysis or execution capabilities.
- [ ] Verify HCE support for `mcpServer.bundledSkillsProvider` separately from file-based skill delivery. Do not assume managed agents automatically receive or execute installed skills.

### Candidate inventory: Magento XML and project intelligence

| Feature family | Adaptation boundary |
| --- | --- |
| DI XML declarations | Build on the demonstrated service; verify preferences, virtual types, arguments, and global/area declarations separately. These are declarations, not PHP validity or effective runtime configuration. |
| UI components | Existing component-definition lookup by XML filename is a strong candidate; component JavaScript semantics remain separate. |
| ACL and admin menus | Existing resource hierarchy, menu entries, and associated resource declarations are strong candidates using shared snapshots. |
| Modules and themes | Module lookup/directories, theme metadata, module dependencies and sequence references require working indexes and root configuration. Do not infer required dependencies or effective enablement from sequence declarations alone. |
| Layout | Handles, blocks, containers, and update references require the custom index opt-in and compatibility with HCE virtual files. The current combined query fails explicitly. |
| System configuration | Section/group/field lookup and references require the existing XML indexes; PHP source/backend/frontend models require PHP semantics. |
| Declarative database schema | Table/column declarations, references, and completion candidates require index adaptation; XML declarations do not prove deployed database state. |
| MFTF | Tests/inheritance, action groups, data entities, pages, sections, and selectors require the corresponding XML indexes. |
| File references | Module-qualified paths and template/asset locations require reliable module/root resolution. PHP block/template semantics and JavaScript resolution remain separate. |
| Cron, Web API, and product-type XML | Assess declaration lookup and separate current dependency/registration boundaries. PHP implementation and method validation remain unavailable. |
| Indexing scope | Exclusion previews are candidates; apply/update/reset operations, search scopes, and additional library roots require supported HCE workspace/index APIs. |
| Release metadata | Published release catalog discovery and version metadata are candidates. PHP-backed release snapshot preparation and compatibility scans are a separate dependency gate. |

### Candidate inventory: XML diagnostics and editor-facing intelligence

Extract reusable analysis from existing inspection wrappers when needed; do not assume `localInspection` or annotator registration executes in HCE. Some rules below also need cross-file index support.

| Existing inspection family | Candidate diagnostic coverage |
| --- | --- |
| Observer declarations | Duplicate declarations, scope relationships, and disabled-observer references. |
| Plugin declarations | Duplicate names/declarations and disabled-plugin references. |
| Default-layout caching | `cacheable="false"` warnings. |
| Module declarations | Declared module name versus directory structure. |
| Module scope | Configuration files placed in inappropriate areas. |
| ACL resources | Empty IDs and missing titles, considering declarations elsewhere. |
| Plugin type attributes | Required/nonempty values; class existence remains PHP-dependent. |
| Preferences | Required/nonempty source and target values; PHP validity remains separate. |
| Virtual types | Required/nonempty source types; PHP validity remains separate. |

Additional candidate outputs:

- [ ] Completion for XML modules, virtual types, events, layout entities, UI components, menus, paths, configuration tags, system fields, declarative schema, and MFTF entities, after verifying the relevant indexes and completion API.
- [ ] Declaration navigation, related declarations, and source locations through MCP or supported LSP responses. Gutter markers and other desktop presentation should become useful query/navigation results rather than assumed desktop UI support.
- [ ] Existing XML quick fixes as explicit edit operations only after a supported edit API and validation are established. Read-only queries must remain separate from edits.

### Deferred until the runtime supplies the required semantic services

These are dependency-gated feature families, not promises to rebuild language services inside this plugin:

- **PHP:** method interception (`plugins_for_method`), class/interface/member references and completion, constructor argument checks, plugin signatures, DI type validity, Web API service/method checks, cron method checks, `registration.php` validation, PHP event dispatch discovery, block/PHTML relationships, and PHPUnit fixture navigation.
- **JavaScript/HTML/JSON integrations:** RequireJS mappings/dependencies/preferences/mixins, Knockout templates/regions/display areas, `text/x-magento-init`, `data-mage-init`, and UI-component JavaScript references. Audit their full dependency chains; XML or JSON availability alone is insufficient.
- **GraphQL:** resolver navigation and validation require both GraphQL integration and PHP analysis.
- **Upgrade compatibility:** semantic release snapshot preparation and deprecation, removed-symbol, non-API, and implementation-detail checks require their PHP-backed analysis and a working inspection pipeline. The existing XML compatibility rules also rely on that coverage. PHP parsing for context/RAG does not establish semantic equivalence.

### Proposed sequence and acceptance gates

1. **First: review and publish the reproducible HCE harness, then adapt CLI discovery and skill delivery.** Keep measured runtime/build identity, fixture isolation, transport/schema discovery, and explicit capability boundaries. Validate actual processes where needed; a successful tool listing is insufficient.
2. **Next: extend the working XML path.** Verify DI branches, UI component and ACL/menu queries against the existing fixtures and corresponding PhpStorm results. Retain source evidence and static-analysis limits.
3. **Next: establish durable configuration and custom index support.** Obtain the supported HCE settings lifecycle and `IndexConfiguration.keyEnumerableIndexes` mechanism; validate virtual-file behavior before enabling module, theme, layout, MFTF, and schema features.
4. **Then: adapt diagnostics, navigation, completion, and explicit fixes.** Verify the actual HCE execution/transport path rather than relying on registration metadata. Preserve existing IDE behavior.
5. **Later: reassess PHP, JavaScript, GraphQL, and compatibility analysis only against an obtainable distribution providing the required services.** Do not substitute text matching and claim equivalent semantics.

Acceptance for each delivered increment:

- [ ] Run the actual engine without a desktop window; open/configure a disposable fixture and discover schemas before calling tools.
- [ ] Check expected entities and source locations, live disk updates, readiness, cancellation, unavailable capabilities, partial coverage, and successful empty results; shut down cleanly. A controlled incomplete-indexing transition remains an outstanding HCE check.
- [ ] Keep HCE results separate from headless PhpStorm/WebStorm verification and distinguish LSP tool bridging from standard MCP HTTP. Test an HTTP adapter separately if one is introduced.
- [ ] Reuse existing services/indexes and add only host adaptation justified by concrete failures. Preserve public contracts and existing PhpStorm/WebStorm behavior; keep code creation outside this track.
- [ ] Resolve supported installation, SDK/API stability, and deployment licensing before announcing supported HCE integration. The local experiment used the documented trial mechanism; unattended agentic/hosted deployment and redistribution remain unresolved. See [activation documentation](https://www.jetbrains.com/help/intellij-vscode/Register.html) and [JetBrains' 1.0 announcement](https://blog.jetbrains.com/idea/2026/10/intellij-idea-s-java-and-kotlin-for-cursor-and-vs-code-hits-1-0/).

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
