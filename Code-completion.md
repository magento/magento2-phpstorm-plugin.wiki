## Reference navigation / Code completion

### Navigate to configuration

With Magento integration enabled and PHP support available, open a PHP class or interface and click the XML gutter icon beside its declaration. The **Navigate to configuration** popup lists matching configuration references and their XML file paths. In 2026.3.6 results include references to the class, its proxies and factories, and static references, including files that do not contain the exact class name; classes whose names merely start with the selected name are excluded. Select a result to navigate to it.

In XML class references, you can also navigate to PHP namespace segments, including segments with uppercase names.

### PHP completion for Magento, Hyvä, and Magewire

Completion recognizes return types from Hyvä and Magewire view models, factories, checkout forms, evaluation types, and flash messages, as well as Magento validator, message, and unit-test object factories.

Argument suggestions include area codes, filesystem directories, sort directions, SQL condition operators, and store and website scopes.

### Line markers from a Plugin class to a Target class

![](./images/1-0-0/16-plugin-target-line-markers.gif)

### MFTF support

Support of the most commonly used MFTF XML directives.

* Page URL completion and reference

![](./images/1-0-0/17-mftf-page.gif)

* Action group completion and reference

![](./images/1-0-0/18-mftf-action-group.gif)

* Test extends attribute completion and reference

![](./images/1-0-0/19-mftf-test.gif)

* Selector completion and reference

![](./images/1-0-0/20-mftf-selector.gif)

### RequireJS mapping support

The RequireJS configuration file `requirejs-config.js` is commonly used in the different areas of Magento 2.You can use it to create aliases for a component.

* Reference on injected argument

![](./images/1-0-0/21-require-js-reference-js.gif)

* Completion and reference in XML

![](./images/1-0-0/require-js-reference-xml.gif)

### GraphQL support (Optional, Requires GraphQLJS plugin)

Sometimes, you may need to quickly navigate from GraphQL resolver to schema and vice versa. We added line markers to make that easier. To use this functionality, install the [GraphQLJS plugin](https://plugins.jetbrains.com/plugin/8097-graphql).

![](./images/1-0-0/22-graphql-line-marker.gif)

### PHP class and method reference in the crontab.xml

![](./images/2-0-0/crontab-min.gif)

### Parent menu item reference in the menu.xml

![](./images/2-0-0/menu.gif)

### Disabled observers in `events.xml`.

![](./images/3-2-0/2disabledobserver-min.gif)

### Line markers from a Test class to a Fixture file (integration and API functional tests)

![](./images/3-2-0/3fixture-min.gif)

### Code completion for configs

Code completion for `system.xml`

![](./images/4-4-0/system-xml.gif)

and `config.xml` 

![](./images/4-4-0/config-xml.gif)
