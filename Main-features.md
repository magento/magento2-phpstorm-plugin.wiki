## Release and security notifications

See recent Magento Open Source, Adobe Commerce, and Mage-OS updates directly in your IDE. Automatic hourly checks and **Tools → Check Magento Updates** keep release notices separate from security alerts, with links to details, a one-day snooze, and recognition of supported local patch configuration.

Available since **2026.3.4** across supported PHP and non-PHP IDEs. **2026.3.4-p1** improves monthly Cloud Patches recognition. Checks cover recent publications and do not verify production deployment.

![Release and security notifications — sample data](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/assets/notifier-notifications.png)

*Actual IDE screenshot using a demonstration project and sample advisories.*

### [Setup, screenshots, and notification guide](https://github.com/magento/magento2-phpstorm-plugin/wiki/Release-and-Security-Notifications)

## Code generation

Code generation is one of the most wanted features in the Magento community. There is a bunch of existing open-source solutions, however, generating code using the IDE seems to be the most convenient way to go. Therefore several actions were created to help with common Magento 2 customizations. This list will be extended in the future. All templates used for generation can be found and edited in Preferences/Settings | Editor | File and Code Templates.
To use this functionality you need to right-click on the module directory (some items are available for other dirs) and select a needed item in the context menu.

### New module

New Magento 2 modules can be created from the context menu or by pressing Ctrl(⌘)+N.

![](./images/1-0-0/1-new-module.gif)

### [More](https://github.com/magento/magento2-phpstorm-plugin/wiki/Code-generation)

## Inspections

### Plugin inspection in the scope of PHP class

Inspection highlights the following cases:
* Plugin declared for a final class
* Plugin declared for a final method
* Plugin declared for a constructor
* Plugin declared for a not public method
* Plugin declared for a static method
* Incompatible parameter
* Redundant parameter

![](./images/1-0-0/11-plugin-inspection.gif)

### [More](https://github.com/magento/magento2-phpstorm-plugin/wiki/Inspections)

## Reference navigation / Code completion

### Line markers from a Plugin class to a Target class

![](./images/1-0-0/16-plugin-target-line-markers.gif)

### [More](https://github.com/magento/magento2-phpstorm-plugin/wiki/Code-completion)

## Copy Magento Path action

Ability to copy Magento Path for JS, PHTML, CSS, and other files.

![](./images/4-0-0/copy-js-path.png)

## MCP integration

Connect your AI assistant through JetBrains MCP to generate Magento code, inspect project configuration, and check upgrade compatibility with `magento_scaffold`, `magento_inspect`, and `magento_compatibility`. Magento CLI environment discovery and bundled agent skills help the assistant work with your project.

In non-PHP JetBrains IDEs, MCP support is limited to PHP-independent tools such as `get_magento_root_path` and `describe_magento_cli_environment`. Code generation, inspection, and compatibility analysis tools require a PHP-capable IDE.

### [MCP setup guide](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP)

## Run the Upgrade Compatibility Tool

Ask your assistant to scan a module or path with the built-in UCT through [MCP](https://github.com/magento/magento2-phpstorm-plugin/wiki/MCP#upgrade-compatibility-checks).

For external UCT runs on large projects, set **PHP memory limit** in the Upgrade Compatibility Tool run configuration, for example `2G`. Leave it empty to use the PHP interpreter's setting.

### [More info about UCT](https://developer.adobe.com/commerce/php/best-practices/phpstorm/run-configuration/)
