# Model Context Protocol (MCP)

The Magento PhpStorm plugin can expose Magento-specific IDE tools through JetBrains MCP.

You can use these tools with Codex, Junie, Claude Code, Cursor, and other MCP-compatible assistants.

Plugin version 2026.3.5 requires a JetBrains IDE from the 2026.2 line or newer (build 262.8665.265 or later). Install and enable the Magento 2 and Adobe Commerce plugin, open your Magento project, and check its Magento settings. If `Settings | Tools | MCP Server` is missing, make sure the IDE's bundled MCP Server plugin is enabled.

In WebStorm and other IDEs without the PHP plugin, your assistant can find modules, DI declarations, observers, layouts, UI components, and ACL and menu entries. CLI environment and magerun discovery are also available. Finding plugins that intercept a particular method, generating Magento code, and running compatibility checks require a PHP-capable IDE.

## 1. Enable the IDE MCP server

Open `Settings | Tools | MCP Server`, enable `Enable MCP Server`, and confirm the warning dialog.

![](./images/mcp/4_enable_mcp.png)

## 2. Check exposed Magento tools

Open `Settings | Tools | MCP Server | Exposed Tools` and make sure the Magento tools you need are enabled. Look for tools such as `magento_inspect`, `describe_magento_cli_environment`, and `magento_magerun`. In a PHP-capable IDE, `magento_scaffold` and `magento_compatibility` are also available. Available tools depend on your plugin version and IDE.

## 3. Connect your assistant

Choose the setup that matches where you use your assistant:

### External assistant

For an assistant running outside JetBrains AI Assistant, open `Settings | Tools | MCP Server`. Under `Clients Auto-Configuration`, click `Auto-Configure` for your client, then restart it. If your client is not listed, use `Manual Client Configuration` and follow its instructions for adding an MCP server. See the [JetBrains setup guide](https://www.jetbrains.com/help/phpstorm/mcp-server.html#external-client-setup).

### Codex in JetBrains AI Assistant

1. In `Settings | Tools | MCP Server`, copy the HTTP Stream configuration from `Manual Client Configuration`.
2. Open `Settings | Tools | AI Assistant | Model Context Protocol (MCP)`, add an HTTP server, and paste the configuration. Click `Apply`.
3. Open `Settings | Tools | AI Assistant | Agents` and enable `Pass custom MCP servers`.
4. On the MCP Server settings page, click `Auto-Configure` for Codex, save your settings, and restart the client if needed.

For more detail, see [JetBrains' Codex setup instructions](https://www.jetbrains.com/help/ai-assistant/codex-agent.html#enable-use-of-external-tools).

## 4. Verify in chat

If the changes are not applied immediately, restart the client. Then ask the assistant whether Magento tools are available in the current session.

You should see Magento-specific capabilities such as layout and DI lookups and Magento CLI environment discovery. The available capabilities depend on your IDE and plugin version. For example, a PHP-capable IDE can also expose code generation and compatibility checks.

![](./images/mcp/9_verify_prompt.png)

## Suggested AGENTS.md instructions

For projects using the Magento 2 and Adobe Commerce plugin, merge the following block into the project's `AGENTS.md`. If your assistant uses a different project instructions file, put the block there instead. Configure the MCP connection first; instructions alone do not enable the tools.

These instructions help your assistant use the plugin's Magento tools consistently. Your open IDE project and the Magento configuration in the plugin settings provide the project context.

```markdown
## Magento and Adobe Commerce MCP

- Discover the available Magento MCP tools before choosing how to inspect the
  project or run Magento commands. Prefer the relevant MCP tool for supported
  lookups and analysis. Use filesystem or shell inspection when the task is not
  covered; if MCP is unavailable, explain that limitation before falling back.
- Before running Magento CLI, PHP, Composer, n98-magerun, or project Docker
  wrappers, call `describe_magento_cli_environment`. Use the returned project-local
  wrapper invocation and working directory instead of guessing a path or using a
  global binary.
- Before executing container commands, check required services with the project's
  status wrapper or Compose wrapper. A detected wrapper does not prove
  that its runtime is available. Resolve failures within the requested task;
  do not switch to host binaries because a container is stopped.
- Use `magento_magerun` to discover installed n98-magerun commands and their
  options when available. Do not install tools or start services solely to obtain
  metadata; report an unavailable runtime. If the MCP tool is absent, use the
  detected wrapper with `list` or targeted `--help` within the requested scope.
  A remembered command list is not proof of installed capabilities.
- Check actual tool status, messages, and command output as well as exit codes.
  Report Docker access, stopped-service, and missing-installation errors
  accurately; do not treat a failed runtime check as a successful command list.
```

After saving the instructions, try asking your assistant: "Show the magerun commands available in this project."

For detailed inspection and generation workflows, install or update the [bundled agent skills](#bundled-agent-skills).

## Available Magento MCP features

Your assistant can help you explore your project, work with CLI tools, generate code, and check upgrade compatibility. The examples below are questions you can ask in chat; you do not need to call MCP tools yourself. Availability depends on your IDE and plugin version.

### Magento CLI environment discovery

Your assistant can find the project's Magento, Composer, PHP, and Docker command wrappers and use the appropriate project environment. This is useful when your Magento installation runs in containers or remotely, provided the project has wrappers for that environment.

> How should I run Magento CLI commands in this project?

### n98-magerun2

Since version 2026.3.5, `magento_magerun` helps your assistant discover commands and help for the installed n98-magerun2, including project-specific commands. It can also prepare settings for connecting to magerun's own MCP server; it does not apply those settings or start the server.

> Which magerun commands are available in this project?

> What does the magerun `sys:info` command do?

Command discovery does not install magerun or start stopped services. If the installation or its runtime is unavailable, the assistant can explain what it found.

### Project lookup and navigation

Your assistant can find modules and Magento configuration, including DI declarations, event observers, layouts, UI components, and ACL and menu entries.

> Find the observers registered for `sales_order_place_after`.

In a PHP-capable IDE, your assistant can also find plugins that intercept a particular method.

### Project and code generation

In a PHP-capable IDE, your assistant can create modules and common Magento components, including plugins, observers, controllers, CLI commands, blocks, view models, CRUD entities, and EAV attributes.

> Create a Magento module named `Acme_Example`.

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
- `magento-inspect` for project lookup, CLI and magerun discovery, and compatibility analysis. Update this skill in Magento settings to get the latest workflows.

Skills can be installed into the project skill folder or supported agent-specific skill folders, then customized for project-specific prompts, commands, and delivery conventions.
