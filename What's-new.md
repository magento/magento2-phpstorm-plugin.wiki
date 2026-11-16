## 2026.3.6-p1 — MCP discovery and agent skills

[Release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6-p1) · [MCP guide](MCP#bundled-agent-skills)

- Discover the Magento tools available in the current session with `magento_intelligence`, and check or install selected bundled skills with `magento_skills`.
- Use the new `magento-magerun` skill alongside `magento-inspect` and `magento-scaffold`. Install to supported project or agent folders; existing customized skills are preserved by default. The tool can suggest `AGENTS.md` links without editing the file.
- Find setup tools when Magento support is disabled or the root has not yet been configured. Magerun discovery also accepts commands beginning with an underscore.

## 2026.3.6

[Release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6) · [Project configuration and indexing](Project-configuration-and-indexing) · [MCP](MCP) · [Inspections](Inspections) · [Code completion](Code-completion) · [Code generation](Code-generation)

### New

- Configure the Magento root and integration state through MCP, and preview or manage indexing exclusions in settings or MCP. Runtime and generated-file exclusions are enabled by default; `generated/code` remains indexable. See [Project configuration and indexing](Project-configuration-and-indexing).
- Discover DDEV environments for Magento CLI workflows, including Magerun installed inside the container. See [MCP](MCP).

### Compatibility and security

- Plugin 2026.3.6 requires PhpStorm, WebStorm, or IntelliJ IDEA 2026.3 or later (minimum build `263.7307.114`). PHP-dependent features also require the JetBrains PHP plugin.
- **Update and restart your IDE separately.** Updating this Magento plugin does not patch the IDE's host runtime, embedded browser, or `jetbrainsd`; the latter requires version 0.9.9728 or later. See the [release](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6) and [JetBrains security advisory](https://blog.jetbrains.com/security/2026/10/compromised-emudhra-certificates-ides/) for details.

### Fixes

- Inspections run on writable project files in `app/code`, `app/design`, `lib/web`, and marked Magento content roots despite Reader Mode. Stored skip-inspection levels on these files are reset once per project and when a root is marked. Content-root marking on Windows, the `app/design` icon and path boundary checks are also corrected. See [Inspections](Inspections).
- Navigation to configuration includes exact class references, proxies, factories, and static references; XML navigation recognizes uppercase PHP namespace segments. See [Code completion](Code-completion).
- Plugin generation preserves array defaults and strings containing `=`, and handles nullable scalar and scalar-union parameters. The View Model action hides safely if bundled IDE resources are missing; repair the IDE installation in that case. See [Code generation](Code-generation).
- `di.xml` class inspection correctly distinguishes actual class names containing `Factory` from generated factories. Module highlighting avoids an index-storage error.
- Upgrade Compatibility Tool preparation works while indexing and resolves inherited deprecations from the prepared release; interface method calls are reported once against the receiver interface. See the [UCT roadmap](UCT-Roadmap).
- `magento_inspect` and `magento_scaffold` accept help requests without parameters their help mode does not use.

## 2026.3.5

[Release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.5) · [MCP](MCP) · [UCT roadmap](UCT-Roadmap)

### New and improved

- In WebStorm, virtual types support completion and navigation, plugin and observer declarations have inspections, and XML events have completion. The shared `magento_inspect` queries can find modules, DI configuration, observers, layouts, UI components, and ACL/menu entries without the PHP plugin.
- The Upgrade Compatibility Tool can prepare missing current and target release data. Its **Exclude Paths** setting skips selected paths in its built-in report, editor inspections, and MCP compatibility analysis. These scan exclusions are separate from IDE indexing exclusions. Enabling UCT also enables its inspections in a project-specific inspection profile; editor inspections use the same release data as the report and MCP analysis.
- MCP CLI discovery selects project wrappers deterministically. `magento_magerun` discovers installed commands and prepares native MCP configuration. DDEV support was added later, in 2026.3.6.
- Generated admin edit forms include **Save and Continue Edit**.
- In Magento settings, **Published within** selects Month, Week, 2 days, or 12 hours for release and security notifications. This applies to manual and automatic checks; automatic checks still run hourly. Notices show publication age. Older advisories can still apply outside the selected window.

### Fixes and compatibility

- PHP constants used in `di.xml` constant arguments and array items are no longer marked unused. UCT handles real classes and members ending in `Factory` without mistaking them for generated factories or proxies.
- Generated CLI descriptions preserve quotes and backslashes; generated admin menus omit an empty parent and entity scaffolds use entity-specific ACL and menu identifiers. View Model scaffolding no longer performs a slow operation on the UI thread.
- MCP tool discovery and settings controls were updated for supported IDE versions, including 2026.3.

## 2026.3.4-p1 — better recognition of Cloud security fixes

Monthly security fixes applied through Cloud Patches are recognized more accurately. The check accounts for all relevant components, including Adobe Commerce and B2B where installed, rather than treating an incomplete fix as full coverage. Resolved security alerts disappear after a recheck confirms coverage.

After applying patches, use **Tools → Check Magento Updates** to refresh the result. Local patch status does not verify the state of a deployed store.

[Release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.4-p1)

## 2026.3.4 — release and security notifications

Stay informed about recent Magento Open Source, Adobe Commerce, and Mage-OS releases and security advisories directly in your IDE. The feature works in all supported IDEs, including supported non-PHP IDEs such as WebStorm.

- Check automatically every hour or on demand through **Tools → Check Magento Updates**.
- See separate release and security notices, with links to release details and security reports.
- Snooze a finding for one day or switch off automatic checks for the project.
- Recognize supported local patch configuration when evaluating security advisories.

![Separate release and security notices in WebStorm](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/assets/notifier-notifications.png)

*Actual screenshot of the released plugin using a demonstration project and sample advisories.*

These releases show findings published within the past month. A quiet check does not rule out older advisories or verify your production deployment.

**[Read the illustrated setup and notification guide](https://github.com/magento/magento2-phpstorm-plugin/wiki/Release-and-Security-Notifications).**

Also fixed: **New Entity** keeps the property name or type you are still editing when you click OK, instead of using the previous value.

[Release notes](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.4)

## Earlier releases

- [2026.3.3](https://github.com/magento/magento2-phpstorm-plugin/wiki/2026.3.3-Release)
- [All releases](https://github.com/magento/magento2-phpstorm-plugin/releases)
