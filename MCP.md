# Model Context Protocol (MCP)

The Magento PhpStorm plugin can expose Magento-specific IDE tools through JetBrains MCP.

The screenshots below use Codex as the example MCP client. The same Magento MCP server can also be used from other MCP-compatible agents and clients, such as Junie, Claude Code, Cursor, and similar tools.

Non-PHP JetBrains IDEs are supported with limited Magento MCP capabilities. PHP-independent tools such as `get_magento_root_path` and `describe_magento_cli_environment` are available there, while code generation, inspection, and compatibility analysis tools require a PHP-capable IDE.

Before starting, make sure your IDE already includes both `Settings | Tools | MCP Server` and `Settings | Tools | AI Assistant | Model Context Protocol (MCP)`.

## 1. Enable the IDE MCP server

Open `Settings | Tools | MCP Server`, enable `Enable MCP Server`, and confirm the warning dialog.

![](./images/mcp/4_enable_mcp.png)

## 2. Check exposed Magento tools

Open `Settings | Tools | MCP Server | Exposed Tools` and verify that `MagentoMcpToolset` is enabled.

![](./images/mcp/5_check_if_tools_are_there.png)

## 3. Copy the MCP client config

In `Settings | Tools | MCP Server`, find the `Codex` client entry, open the `Auto-Configure` menu, and click `Copy Config`.

Codex is used here as the example because the IDE can prepare the client configuration for it automatically.

![](./images/mcp/6_copy_config.png)

## 4. Add the server to the MCP client

Open `Settings | Tools | AI Assistant | Model Context Protocol (MCP)`, add a new `HTTP` MCP server, and paste the copied JSON configuration.

Leave `Automatically enable new and changed MCP servers` enabled, then click `OK`.

![](./images/mcp/7_paste_config.png)

![](./images/mcp/8_click_ok.png)

If you use another MCP client such as Junie, Claude Code, or Cursor, use the same copied server configuration in that client instead of the Codex-specific screen shown here.

## 5. Verify in chat

If the changes are not applied immediately, restart the client. Then ask the assistant whether Magento tools are available in the current session.

You should see Magento-specific capabilities such as module generation, EAV attribute generation, layout and DI lookups, upgrade compatibility checks, and Magento CLI environment helpers.

![](./images/mcp/9_verify_prompt.png)

## Suggested AGENTS.md instructions

For projects using the Magento 2 and Adobe Commerce plugin, merge the following block into the project's `AGENTS.md`. If your assistant uses a different project instructions file, put the block there instead. Configure the MCP connection first; instructions alone do not enable the tools.

This makes MCP discovery an explicit first step, including when a prompt contains a file or script attachment.

```markdown
## Magento and Adobe Commerce MCP

- Discover the available Magento MCP tools before choosing how to inspect the
  project or run Magento commands. Prefer the relevant MCP tool for supported
  lookups and analysis. Use filesystem or shell inspection when the task is not
  covered; if MCP is unavailable, explain that limitation before falling back.
- Pass the absolute IDE project directory as `projectPath` whenever known.
  Keep it distinct from the configured Magento root, which may be nested in `src/`.
- Before running Magento CLI, PHP, Composer, n98-magerun, or project Docker
  wrappers, call `describe_magento_cli_environment`. Use the returned project-local
  wrapper invocation and working directory instead of guessing a path or using a
  global binary. Keep Magento source edits under the configured Magento root;
  valid wrappers can live outside that root.
- For container commands, check required services with the project's status
  wrapper or Compose wrapper before execution. A detected wrapper does not prove
  that its runtime is available. Resolve failures within the requested task;
  do not switch to host binaries because a container is stopped.
- Verify installed n98-magerun commands and options through the available MCP
  command-discovery tool. If that capability is absent, use the detected wrapper
  with `list` or a targeted `--help` when execution is needed. A built-in command
  snapshot or remembered command list is not proof of installed capabilities.
- Check actual tool status, messages, and command output as well as exit codes.
  Report Docker access, stopped-service, and missing-installation errors
  accurately; do not treat a failed runtime check as a successful command list.
```

For example, if the IDE project is `/work/shop` and Magento is in `/work/shop/src`, pass `/work/shop` as `projectPath`. If discovery selects `./bin/n98-magerun2` at the project root, run it from `/work/shop`; do not rewrite it to `./src/bin/n98-magerun2`.

For detailed inspection and generation workflows, install or update the [bundled agent skills](#bundled-agent-skills).

## Available Magento MCP features

The Magento MCP integration provides project lookup, code generation, upgrade compatibility checks, CLI environment discovery, and bundled agent skills.

Feature availability depends on the IDE. PhpStorm and other PHP-capable IDEs expose the full Magento MCP toolset. Non-PHP IDEs expose only PHP-independent tools.

### Magento CLI environment discovery

The `describe_magento_cli_environment` tool helps the agent detect project-local Magento CLI wrappers before running commands. This is especially useful in setups that expose wrapper scripts such as `bin/magento`, `bin/php`, `bin/composer`, or `bin/n98-magerun2`.

The tool checks configured wrapper candidates directly on the filesystem and reports only wrapper scripts that currently exist.

### Project lookup and navigation

The `magento_inspect` tool helps an agent answer Magento-specific questions about the current project with a compact three-step flow:

1. Call `magento_inspect` with mode `help` to list query types.
2. Call mode `detailed_schema` with one `queryType` to load only the parameters for that query.
3. Call mode `query` with `queryType` and `parametersJson` to run the inspection.

Supported query types:

- `module`
- `di_config`
- `plugins_for_method`
- `observers_for_event`
- `layout_entities`
- `ui_component`
- `acl_or_menu`

### Project and code generation

The `magento_scaffold` tool can inspect the opened project and generate common Magento scaffolding directly in it with the same three-step flow:

1. Call `magento_scaffold` with mode `help` to list scaffold types.
2. Call mode `detailed_schema` with one `scaffoldType` to load only the parameters for that scaffold.
3. Call mode `render` with `scaffoldType` and `parametersJson` to create the files.

Supported scaffold types:

- `module`
- `plugin`
- `observer`
- `entity_crud`
- `controller`
- `cli_command`
- `block`
- `view_model`
- `product_eav_attribute`
- `category_eav_attribute`
- `customer_eav_attribute`

The `get_magento_root_path` tool remains available when an agent needs the configured Magento root path for a shell command or another tool.

### Upgrade compatibility checks

Since 2026.3.3, `magento_compatibility` lets your assistant run the built-in Upgrade Compatibility Tool (UCT) on a module, directory, or individual PHP/XML file, including supported PHTML/HTML templates. No separate UCT installation is needed. Enable Magento support and wait for IDE indexing to finish before scanning.

Try asking:

> Check Vendor_Module for compatibility with the next Magento feature release. Show new upgrade issues with file locations.

> Check app/code/Vendor/Module for compatibility with Magento 2.4.8, including issues already present in my current version.

The assistant can discover target versions, check available compatibility data, and download missing release data before scanning. Scans run in the background; you can ask for progress or cancel them. Results include severity, an explanation, and file and line locations. The assistant should retrieve all result pages before summarizing.

By default, the upgrade workflow focuses on issues introduced by the upgrade. Specify a target version when needed, or ask to include existing issues.

Checks cover the built-in PHP/XML rules and available Magento compatibility data; a clean report does not replace upgrade testing.

### Bundled agent skills

Magento settings include an `Agent skills` section with buttons for installing or updating bundled skills:

- `magento-scaffold` for code generation workflows.
- `magento-inspect` for project lookup and compatibility analysis, including target coverage checks, scan progress, and complete results. Update this skill in Magento settings to get the new workflows.

Skills can be installed into the project skill folder or supported agent-specific skill folders, then customized for project-specific prompts, commands, and delivery conventions.
