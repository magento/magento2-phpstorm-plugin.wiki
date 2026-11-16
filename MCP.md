# Model Context Protocol (MCP)

The Magento 2 and Adobe Commerce plugin can expose Magento-specific IDE tools through JetBrains MCP for Codex, Junie, Claude Code, Cursor, and other compatible assistants.

Plugin 2026.3.6 requires a JetBrains IDE in the 2026.3 line or later (build `263.7307.114` or later). Install and enable the Magento plugin, open your project, and check its Magento settings. Some capabilities require the JetBrains PHP plugin. See [Project configuration and indexing](Project-configuration-and-indexing).

Updating the Magento plugin does not patch the IDE host runtime, embedded browser, or `jetbrainsd`. Update and restart your IDE separately. See the [2026.3.6 release](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6) for the security advisory.

## 1. Enable the IDE MCP server

Open `Settings | Tools | MCP Server`, enable `Enable MCP Server`, and confirm the warning dialog. If the page is missing, enable the IDE's bundled MCP Server plugin.

![](./images/mcp/4_enable_mcp.png)

## 2. Check exposed Magento tools

Open `Settings | Tools | MCP Server | Exposed Tools` and enable the tools you need. Shared tools include `get_magento_root_path`, `configure_magento_project`, `get_magento_indexing_exclusions`, `configure_magento_indexing_exclusions`, `describe_magento_cli_environment`, `magento_magerun`, and `magento_inspect`. With the JetBrains PHP plugin, `magento_scaffold` and `magento_compatibility` are also available. Since 2026.3.6-p1, `magento_intelligence` helps discover Magento tools available in the current session, and `magento_skills` reports and installs bundled skills. Tool availability depends on plugin version, IDE, exposed-tool settings, and installed plugins.

## 3. Connect your assistant

### External assistant

Open `Settings | Tools | MCP Server`. Under `Clients Auto-Configuration`, click `Auto-Configure` for your client, then restart it. If it is not listed, use `Manual Client Configuration`. See the [JetBrains setup guide](https://www.jetbrains.com/help/phpstorm/mcp-server.html#external-client-setup).

### Codex in JetBrains AI Assistant

1. In `Settings | Tools | MCP Server`, copy the HTTP Stream configuration from `Manual Client Configuration`.
2. Open `Settings | Tools | AI Assistant | Model Context Protocol (MCP)`, add an HTTP server, paste the configuration, and click `Apply`.
3. Open `Settings | Tools | AI Assistant | Agents` and enable `Pass custom MCP servers`.
4. On the MCP Server settings page, click `Auto-Configure` for Codex, save your settings, and restart the client if needed.

See [JetBrains' Codex setup instructions](https://www.jetbrains.com/help/ai-assistant/codex-agent.html#enable-use-of-external-tools).

## 4. Verify in chat

Restart the client if needed, then ask whether Magento tools are available. Shared tools support layout and DI lookups and CLI environment discovery; PHP support also enables code generation and compatibility checks.

![](./images/mcp/9_verify_prompt.png)

## Suggested AGENTS.md instructions

Merge this block into the project's `AGENTS.md` or the equivalent instructions file. Configure MCP first; instructions alone do not enable tools. The open IDE project and plugin settings provide context.

```markdown
## Magento and Adobe Commerce MCP

- Discover available Magento MCP tools before inspecting the project or running
  commands. Prefer the relevant tool for supported lookups and analysis; use the
  filesystem or shell when the task is not covered. Explain if MCP is unavailable.
- Check project configuration with `configure_magento_project` when needed. IDE
  indexing exclusions are separate from UCT scan exclusions.
- Before running Magento CLI, PHP, Composer, n98-magerun, or project Docker
  wrappers, call `describe_magento_cli_environment`. Use the returned project
  wrapper and working directory, or the returned DDEV `execPrefix` and host
  `cwd`, appending command arguments separately. Check configuration status and
  coverage; the container working directory differs from the host directory.
- Check required services before executing container commands. A detected wrapper
  or static DDEV configuration does not prove runtime availability. Resolve
  failures within the requested task; do not switch to host binaries or another
  runtime because a container is stopped or a command failed.
- Use `magento_magerun` to discover installed commands and options when available.
  Do not install tools or start services solely for metadata; report an unavailable
  runtime. If MCP is absent, use the detected wrapper or DDEV invocation with
  `list` or targeted `--help` within scope. A remembered command list is not
  proof of installed capabilities.
- Check tool status, messages, command output and exit codes. Report runtime
  access, stopped-service, and missing-installation errors accurately.
```

Try asking: “Show the magerun commands available in this project.” For detailed workflows, install or update the [bundled agent skills](#bundled-agent-skills).

## Available Magento MCP features

### Project configuration and indexing

Use `configure_magento_project` to inspect or change integration and the Magento root. Use `get_magento_indexing_exclusions` and `configure_magento_indexing_exclusions` to inspect and manage IDE indexing exclusions. The [guide](Project-configuration-and-indexing) explains settings, examples, path bases and reset behavior.

### Magento CLI environment discovery

`describe_magento_cli_environment` identifies project-local Magento, Composer, PHP and Docker wrappers, preferred and fallback invocations, and working directories. Ask: “How should I run Magento CLI commands in this project?”

In 2026.3.6 it also discovers `.ddev/config.yaml` and ordered `config.*.y*ml` overrides. Supported settings include project name, type, document and Composer roots, runtime versions, and container working directories. Check configuration status and coverage: global configuration, Docker Compose overrides, hooks, environment values, and running-container state are not evaluated. Append the intended command and its separate arguments to the returned `execPrefix` and run it from the returned host `cwd`; the web container working directory is inside the container. General DDEV discovery does not require Magerun.

Discovery is static: it does not establish that DDEV, Docker, the container, or a command is running or accessible. The IDE process needs `ddev` on its PATH and access to DDEV and Docker. If permissions require interaction, run the returned terminal guidance in the IDE Terminal from its reported working directory, resolve the issue, and retry. Do not guess paths or switch runtimes after a failure.

### n98-magerun2

Since 2026.3.5, `magento_magerun` discovers installed n98-magerun2 commands and help, including project-specific commands. In 2026.3.6 it can discover `magerun2` installed inside a DDEV container when no project-local candidate exists. Project-local candidates retain precedence; failure does not trigger automatic fallback.

Use `mode: "status"` for read-only filesystem detection and cached metadata without starting a process. Cached data does not prove runtime availability. `mode: "commands"` and `mode: "command_help"` may probe the selected runtime for version, command catalogue, and help. Check status and messages. Discovery does not install Magerun, start services, or execute application operations. Use the returned invocation and working directory when execution is needed.

`mode: "mcp_config"` prepares native Magerun MCP configuration when supported; it does not start a server or modify the client.

> Which magerun commands are available in this project?
>
> What does the magerun `sys:info` command do?

### Project lookup and navigation

Without the PHP plugin, `magento_inspect` supports `module`, `di_config`, `observers_for_event`, `layout_entities`, `ui_component`, and `acl_or_menu`. XML lookup describes declarations; it does not imply PHP semantic analysis. `plugins_for_method` requires PHP support.

Start with `magento_inspect` arguments `{"mode":"help"}`, then request the schema for the specific query. `magento_scaffold` also accepts `{"mode":"help"}` without unrelated placeholder parameters, but requires PHP support.

> Find the observers registered for `sales_order_place_after`.

### Project and code generation

With the JetBrains PHP plugin, `magento_scaffold` can create modules and common Magento components, including plugins, observers, controllers, CLI commands, blocks, view models, CRUD entities, and EAV attributes.

> Create a Magento module named `Acme_Example`.

### Upgrade compatibility checks

Since 2026.3.3, `magento_compatibility` runs the built-in Upgrade Compatibility Tool (UCT) on a module, directory, or individual PHP/XML file, including supported PHTML/HTML templates. It requires PHP support. No separate UCT installation is needed. Enable Magento support and wait for IDE indexing to finish before scanning.

> Check Vendor_Module for compatibility with the next Magento feature release. Show new upgrade issues with file locations.
>
> Check app/code/Vendor/Module for compatibility with Magento 2.4.8, including issues already present in my current version.

The assistant can discover target versions, check data, and download missing release data before scanning. Scans run in the background; ask for progress or cancel them. Results include severity, explanation, and file and line locations. Retrieve all pages before summarizing.

By default, the workflow focuses on issues introduced by the upgrade. Specify a target version or ask to include existing issues. Checks cover built-in PHP/XML rules and available Magento compatibility data; a clean report does not replace upgrade testing.

### Bundled agent skills

Magento settings include an `Agent skills` section with buttons for installing or updating bundled skills:

- `magento-scaffold` for code generation workflows.
- `magento-inspect` for project lookup and analysis workflows.
- `magento-magerun` for n98-magerun2 discovery and usage workflows (since 2026.3.6-p1).

In 2026.3.6-p1, ask the assistant to use `magento_skills` to check status or install selected bundled skills. Status is read-only; installation requires an explicit nonempty skills list. Supported targets, relative to the IDE project root, are `project` (`skills/`), `agents` (`.agents/skills/`), `codex` (`.codex/skills/`), and `claude` (`.claude/skills/`). Existing customized skills are preserved by default; overwriting requires an explicit choice. The tool can suggest instructions or links for `AGENTS.md` but does not edit it. Installation is available without PHP support, before Magento integration is configured, and during indexing; the `magento-scaffold` workflow itself requires the PHP plugin.

Bundled skills may also be exposed directly to compatible IDE agents depending on the IDE build and agent skill policy. Check the current session rather than assuming that a skill or tool is available. See the [2026.3.6-p1 release](https://github.com/magento/magento2-phpstorm-plugin/releases/tag/2026.3.6-p1).
