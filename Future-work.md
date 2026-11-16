Explore planned improvements for the Magento 2 and Adobe Commerce plugin. Each roadmap describes the problems to solve, proposed priorities, and acceptance criteria. These plans are not a list of released features.

## Strategic future directions

- **AI-assisted generation (2028–2029):** Begin phasing out manual IDE code-generation menus, dialogs, and wizards during 2028–2029 in favor of AI-assisted generation. Keep existing generators maintenance-only until retired, with correctness, security, and compatibility fixes. Keep user-facing documentation clear about available features, planned removals, and migration paths.
- **PHP-independent Magento module workflow (long term):** Pursue a “PHP-less” workflow for Magento module development using WebStorm plus AI tools such as Codex or Claude Code, without requiring a paid PHP IDE subscription. Here, PHP-less means independence from the IDE’s PHP plugin; Magento still requires a PHP runtime. WebStorm has its own [licensing requirements](https://www.jetbrains.com/help/webstorm/register.html). A workflow with no paid IDE subscription is a separate goal using a free editor or CLI; AI tool costs are separate.

Released progress toward PHP-independent workflows, including project configuration, indexing exclusions and DDEV discovery, is described in [Delivered in 2026.3.6](MCP-and-AI-Roadmap#delivered-in-202636). These improvements do not imply full feature parity between PhpStorm and WebStorm.

Context: [PR #2765 — manual generator maintenance and PHP-independent, AI-assisted development](https://github.com/magento/magento2-phpstorm-plugin/pull/2765).

## MCP and AI

Make existing AI-assisted workflows more reliable, and extend them through continuous research into real developer problems. New capabilities should be backed by evidence, validated against representative tasks, and judged by better outcomes rather than the number of tools.

[Explore the MCP and AI roadmap →](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP-and-AI-Roadmap)

Planned: [environment-change diagnostic checklist](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP-and-AI-Roadmap#planned-environment-change-diagnostics) to establish dependency, database, and Cloud-patch state first during AI bug discovery, before speculative fixes.

Research: [JetBrains Headless Code Engine adaptation](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP-and-AI-Roadmap#research-jetbrains-headless-code-engine-adaptation) for Magento analysis without an open desktop IDE. A local prototype demonstrated MCP tool execution, DI/observer queries, and live updates in the actual engine. The roadmap records the complete candidate inventory, implementation sequence, and unresolved index, settings, inspection, language-service, and deployment requirements; this is not released HCE support.

## Upgrade Compatibility Tool (UCT)

Prioritize trustworthy upgrade findings and reliable analysis, then improve scan scope and method-signature checks. Research GraphQL compatibility after validating concrete needs. The roadmap includes an importance assessment of current issues, evidence gaps, and acceptance criteria.

[Explore the UCT roadmap →](https://github.com/magento/magento2-phpstorm-plugin/wiki/UCT-Roadmap)

## Adobe Commerce App Builder

Make integrations easier to understand and troubleshoot: navigate between events, webhooks, actions, and handler code; catch configuration mistakes earlier; and simplify reproducing integration failures.

[Explore the App Builder roadmap →](https://github.com/magento/magento2-phpstorm-plugin/wiki/Adobe-Commerce-App-Builder-Roadmap)

## Magento template coverage

See which Luma and Hyvä template expressions and interactions your tests exercise, directly in the editor. Import reports from different tools, map results to the correct theme overrides, and clearly distinguish uncovered code from missing or outdated measurements.

[Explore the template coverage roadmap →](https://github.com/magento/magento2-phpstorm-plugin/wiki/Magento-Template-Coverage-Roadmap)

## Plugin code coverage and quality

Improve the plugin's reliability and maintainability by gathering Java and Kotlin coverage across all test types, publishing CI reports and badges, and reaching at least 95% line coverage. This concerns the plugin's own codebase.

[Explore the code coverage and quality roadmap →](https://github.com/magento/magento2-phpstorm-plugin/wiki/Code-Coverage-and-Quality-Roadmap)
