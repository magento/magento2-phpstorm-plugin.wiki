## Code generation

Code generation is one of the most wanted features in the Magento community. There is a bunch of existing open-source solutions, however, generating code using the IDE seems to be the most convenient way to go. Therefore several actions were created to help with common Magento 2 customizations. This list will be extended in the future. All templates used for generation can be found and edited in Preferences/Settings | Editor | File and Code Templates.
To use this functionality you need to right-click on the module directory (some items are available for other dirs) and select a needed item in the context menu.

### New module

New Magento 2 modules can be created from the context menu or by pressing Ctrl(⌘)+N.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/1-new-module.gif)

### New module as a separate project

This should be useful for extension developers. When the project is created, the IDE suggests selecting the PHP version and suggests including the Magento source code to PHP including paths.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/2-new-module-project.gif)

### Plugin for a class public method

The action creates a plugin class method along with a plugin declaration record in di.xml in the scope of the specified module and area; a plugin class and di.xml are created if needed.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/3-create-a-plugin.gif)

### Reference
 
The action creates a class along with a preference declaration record in di.xml in the scope of the specified module and area.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/4-overide-class-by-prefference.gif)
 
### Observer

New observers can be created from the context menu. Just right-click on the event name and specify the module, area, and observer name.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/6-observer.gif)

### Block

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/7-block.gif)

### View Model (class)

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/8-view-model.gif)

### GraphQL Resolver

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/9-resolver.gif)

### CLI command

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/1-cli-command.gif)

### CRON group

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/2-cron-group.gif)

### Controller

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/3-controller-generation.gif)

### CRON job

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/5-cron-job.gif)

### View Model with layout declaration

The action for adding a view model to a block and a reference block from the context menu.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/inject-view-model-min.gif)

### Override in Theme action

The action for copying a view file to the appropriate place in a custom place.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/overide-in-theme.gif)

### UI Component Grid

The action for creating a UI Component Grid (Listing).

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/1_grid.jpg)

Action creates the following files:
* Action Controller PHP Class
* menu.xml
* routes.xml
* acl.xml
* Data Provider PHP Class
* Layout file
* UI component file

Example of filling out the form:
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/2_grid.jpg)

Result:
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/3_grid.jpg)

### UI Component Form

The action for creating a UI Component Form.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/1_form.jpg)

Action creates the following files:
* Buttons PHP Classes
* Save Action Controller PHP Class
* View Action Controller PHP Class
* routes.xml
* acl.xml
* Data Provider PHP Class (or di.xml declaration)
* Layout file
* UI component file

Example of filling out the form:
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/2_form.jpg)

Result:
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/3_form.jpg)


### Magento Entity (CRUD)

The action for adding the whole infrastructure for CRUD.

#### Usage

* Create a new module e.g. `Vendor_MyModule`.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/1product.png)

* Open the context menu (right-click to the module directory).
Click to `New -> Module File -> Magento 2 Entity`.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/2contextmenu.png)

* Specify the Entity Name, DB table name, and ID field name. Select the `Create Admin UI Components` checkbox.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/3generaltab.png)

* Go to the `Admin UI Components` tab. Check whether all inputs are filled correctly.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/4uicomponentstab.png)

* Go to the `ACL` tab. Check inputs here as well.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/5acltab.png)

* Go to the `Menu` tab. Chose the correct parent menu and specify the sort order.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/6menutab.png)

* Go to the `Properties` tab. Add needed properties (Entity ID added by default).

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/7propertiestab.png)

* Click the `Ok` button to get all files generated.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/8modulestructure.png)

* Check files (e.g data interface)

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/9datainterface.png)

* Run `php bin/magento setup:upgrade`. A new menu item should be accessible in the admin panel.
  
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/10menu.png)

* Click on the menu item to get to the newly added listing.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/11listing.png)

* Click on the `Add New` button to get to the create/edit form.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/12form.png)

* Specify data and save the entity

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/entity/12save.png)

Your entity is ready for extension. Enjoy!

### Email templates

The action for adding Email Template files from the context menu.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/1template-min.gif)

### Web API declaration

![](./images/4-0-0/web-api-declaration-2-min.gif)

### Web API interface for service (PHP class) generation

![](./images/4-0-0/declare-web-api-interface-min.gif)

### Layout XML file

Added context action for the `layout.xml` file generation

![](./images/4-3-0/8-layout.gif)

### Page Types XML file

![](./images/4-3-0/9-page-types.gif)

### Crontab XML file

![](./images/4-3-0/10-crontab.gif)

### Email Templates XML file

![](./images/4-3-0/11-email-templates.gif)

### Sections XML file

![](./images/4-3-0/12-sections.gif)

### Fieldset XML file

![](./images/4-3-0/13-fieldset.gif)

### View XML file

![](./images/4-3-0/14-view.gif)

### Indexer XML file

Added context action for the `indexer.xml` file generation

![](./images/4-3-0/15-indexer.gif)

### MVIEW XML file

![](./images/4-3-0/16-mview.gif)

### Widget XML file

![](./images/4-3-0/17-widget.gif)

### Extension Attributes XML file

![](./images/4-3-0/18-extension-attr.gif)

### System XML file

![](./images/4-3-0/20-system.gif)

### Config XML file

![](./images/4-3-0/21-config.gif)

### WEB API XML file

![](./images/4-3-0/23-web-api.gif)

### DI XML file

![](./images/4-3-0/24-di.gif)

### ACL XML file

![](./images/4-3-0/25-acl.gif)

### Routes XML file

![](./images/4-3-0/26-routes.gif)

### Data Patch with Customer EAV attribute

![](./images/4-4-0/new_customer_attribute.gif)

### Data Patch with Category EAV attribute

![](./images/4-4-0/new_category_atribute.gif)

### Data Patch with Product EAV attribute

![](./images/4-4-0/new-product-attribute.gif)

### Code generation of Readme file

![](./images/4-4-0/readme.gif)

### Code generation of GraphQl schema file

![](./images/4-4-0/graphql.gif)

## In editor generation of Plugin Methods

New plugin methods can be created from the context menu (generate...) or by pressing Ctrl(⌘)+N.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/10-in-editor-plugin.gif)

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

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/11-plugin-inspection.gif)

### Plugin duplication inspection in the scope of di.xml

This inspection highlights possible accidental plugin duplication. A Plugin name must be unique. In case if overriding is wanted, the best practice is to disable the original plugin and give a unique name to the current plugin.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/12-plugin-duplication-inspection.gif)

### Observer duplication inspection in the scope of events.xml

Inspection for observer declaration records, similar to plugin inspection.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/13-observer-duplication-inspection.gif)

### GraphQL resolver inspection in the scope of PHP class (Requires GraphQLJS plugin)

If a class is configured in `schema.GraphQLs` as a resolver, it should implement one of the resolver interfaces.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/14-resolver-inspection.gif) 

### Cacheable false in the scope of the default layout

This inspection highlights the `cacheable` attribute which is set to be false in default.xml as that can make the whole site uncacheable.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/15-cacheable-false-inspection.gif)

### Module declaration in the scope of the module.xml and registration.php

Inspection checks whether the name of the module declared in `app/code` reflect the folder structure.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/4-module-declaration-module-xml.gif)
![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/6-module-declaration-registration-php.gif)

### GraphQL resolver in the scope of a schema file

Inspection checks whether resolvers declared in schema implement resolver interfaces.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-1/7-schema-resolver-inspection.gif)

### ACL resource inspection
Inspection check ACL resource with a unique identifier to have a `title` attribute.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/acl-inspection-min.gif)

### Web API XML service tag attributes inspections

![](./images/4-0-0/service-tag-inspections-min.gif)

### DI XML preference tag attributes inspections

![](./images/4-0-0/preference-tag-inspections-min.gif)

### DI XML type tag attributes inspections that related to the PHP/Magento types

The `Type` tag inspections (in the di.xml files) detect empty values or invalid values where a Type values (class, interface, virtual type) are expected.

![](./images/4-0-0/type-tag-inspections-1-min.gif)

It also supports recursive inspection for `xsi:type="array"` arguments.

![](./images/4-0-0/type-tag-inspections-2-min.gif)

### DI XML plugin type attribute inspections

![](./images/4-0-0/plugin-tag-inspections-min.gif)

### Virtual type check

Added inspection to check if the type attribute value in the virtual type tag of the `di.xml` is valid

For an empty value:

![](./images/4-4-0/virtual-type-1.png)

For an invalid value:

![](./images/4-4-0/virtual-type-2.png)

## Reference navigation / Code completion

### Line markers from a Plugin class to a Target class

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/16-plugin-target-line-markers.gif)

### MFTF support

Support of the most commonly used MFTF XML directives.

* Page URL completion and reference

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/17-mftf-page.gif)

* Action group completion and reference

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/18-mftf-action-group.gif)

* Test extends attribute completion and reference

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/19-mftf-test.gif)

* Selector completion and reference

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/20-mftf-selector.gif)

### RequireJS mapping support

The RequireJS configuration file `requirejs-config.js` is commonly used in the different areas of Magento 2.You can use it to create aliases for a component.

* Reference on injected argument

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/21-require-js-reference-js.gif)

* Completion and reference in XML

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/require-js-reference-xml.gif)

### GraphQL support (Optional, Requires GraphQLJS plugin)

Sometimes, you may need to quickly navigate from GraphQL resolver to schema and vice versa. We added line markers to make that easier. To use this functionality, install the [GraphQLJS plugin](https://plugins.jetbrains.com/plugin/8097-js-GraphQL).

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/1-0-0/22-graphql-line-marker.gif)

### PHP class and method reference in the crontab.xml

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/crontab-min.gif)

### Parent menu item reference in the menu.xml

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/2-0-0/menu.gif)

### Disabled observers in `events.xml`.

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/2disabledobserver-min.gif)

### Line markers from a Test class to a Fixture file (integration and API functional tests)

![](https://raw.githubusercontent.com/wiki/magento/magento2-phpstorm-plugin/images/3-2-0/3fixture-min.gif)

### Code completion for configs

Code completion for `system.xml`

![](./images/4-4-0/system-xml.gif)

and `config.xml` 

![](./images/4-4-0/config-xml.gif)

## Copy Magento Path action

Ability to copy Magento Path for JS, PHTML, CSS, and other files.

![](./images/4-0-0/copy-js-path.png)

## Run the Upgrade Compatibility Tool
[More info about UCT](https://developer.adobe.com/commerce/php/best-practices/phpstorm/run-configuration/)