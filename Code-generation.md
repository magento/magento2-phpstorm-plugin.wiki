## Code generation

Code generation is one of the most wanted features in the Magento community. There is a bunch of existing open-source solutions, however, generating code using the IDE seems to be the most convenient way to go. Therefore several actions were created to help with common Magento 2 customizations. Existing generators remain available; see [Future work](https://github.com/magento/magento2-phpstorm-plugin/wiki/Future-work#strategic-future-directions) for the planned transition to AI-assisted generation beginning in 2028–2029. All templates used for generation can be found and edited in Preferences/Settings | Editor | File and Code Templates.
To use this functionality you need to right-click on the module directory (some items are available for other dirs) and select a needed item in the context menu.

### New module

New Magento 2 modules can be created from the context menu or by pressing Ctrl(⌘)+N.

![](./images/1-0-0/1-new-module.gif)

### New module as a separate project

This should be useful for extension developers. When the project is created, the IDE suggests selecting the PHP version and suggests including the Magento source code to PHP including paths.

![](./images/1-0-0/2-new-module-project.gif)

### Plugin parameter handling

When generating before, after, or around plugins, 2026.3.6 preserves associative-array defaults and default strings containing `=`. It also handles nullable scalar and scalar-union parameters without incorrectly importing scalar types as classes.

### Plugin for a class public method

The action creates a plugin class method along with a plugin declaration record in di.xml in the scope of the specified module and area; a plugin class and di.xml are created if needed.

![](./images/1-0-0/3-create-a-plugin.gif)

### Reference
 
The action creates a class along with a preference declaration record in di.xml in the scope of the specified module and area.

![](./images/1-0-0/4-overide-class-by-prefference.gif)
 
### Observer

New observers can be created from the context menu. Just right-click on the event name and specify the module, area, and observer name.

![](./images/1-0-0/6-observer.gif)

### Block

![](./images/1-0-0/7-block.gif)

### View Model (class)

![](./images/1-0-0/8-view-model.gif)

### GraphQL Resolver

![](./images/1-0-0/9-resolver.gif)

### CLI command

![](./images/1-0-1/1-cli-command.gif)

### CRON group

![](./images/1-0-1/2-cron-group.gif)

### Controller

![](./images/1-0-1/3-controller-generation.gif)

### CRON job

![](./images/1-0-1/5-cron-job.gif)

### View Model with layout declaration

Add a view model to a block or reference block from the context menu in editable Magento directories. For vendor code, first use **Mark Directory As Magento Code Root** on the directory.

If the View Model injection action is missing and PhpStorm cannot locate its bundled `jsLanguageServicesImpl` resources, repair the IDE installation. In 2026.3.6 the action is hidden in this situation to avoid an action-update exception.

![](./images/2-0-0/inject-view-model-min.gif)

### Override in Theme action

Copy a view file to the appropriate location in a project theme. Module email templates can also be overridden in a selected theme, preserving nested email paths, in both PhpStorm and WebStorm.

![](./images/2-0-0/overide-in-theme.gif)

### UI Component Grid

The action for creating a UI Component Grid (Listing).

![](./images/2-0-0/1_grid.jpg)

Action creates the following files:
* Action Controller PHP Class
* menu.xml
* routes.xml
* acl.xml
* Data Provider PHP Class
* Layout file
* UI component file

Example of filling out the form:
![](./images/2-0-0/2_grid.jpg)

Result:
![](./images/2-0-0/3_grid.jpg)

### UI Component Form

The action for creating a UI Component Form.

![](./images/2-0-0/1_form.jpg)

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
![](./images/2-0-0/2_form.jpg)

Result:
![](./images/2-0-0/3_form.jpg)


### Magento Entity (CRUD)

The action for adding the whole infrastructure for CRUD.

#### Usage

* Create a new module e.g. `Vendor_MyModule`.

![](./images/3-2-0/entity/1product.png)

* Open the context menu (right-click to the module directory).
Click to `New -> Module File -> Magento 2 Entity`.

![](./images/3-2-0/entity/2contextmenu.png)

* Specify the Entity Name, DB table name, and ID field name. Select the `Create Admin UI Components` checkbox.

![](./images/3-2-0/entity/3generaltab.png)

* Go to the `Admin UI Components` tab. Check whether all inputs are filled correctly.

![](./images/3-2-0/entity/4uicomponentstab.png)

* Go to the `ACL` tab. Check inputs here as well.

![](./images/3-2-0/entity/5acltab.png)

* Go to the `Menu` tab. Chose the correct parent menu and specify the sort order.

![](./images/3-2-0/entity/6menutab.png)

* Go to the `Properties` tab. Add needed properties (Entity ID added by default).

![](./images/3-2-0/entity/7propertiestab.png)

* Click the `Ok` button to get all files generated.

![](./images/3-2-0/entity/8modulestructure.png)

* Check files (e.g data interface)

![](./images/3-2-0/entity/9datainterface.png)

* Run `php bin/magento setup:upgrade`. A new menu item should be accessible in the admin panel.
  
![](./images/3-2-0/entity/10menu.png)

* Click on the menu item to get to the newly added listing.

![](./images/3-2-0/entity/11listing.png)

* Click on the `Add New` button to get to the create/edit form.

![](./images/3-2-0/entity/12form.png)

* Specify data and save the entity

![](./images/3-2-0/entity/12save.png)

Your entity is ready for extension. Enjoy!

### Email templates

The action for adding Email Template files from the context menu.

![](./images/3-2-0/1template-min.gif)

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

Context action for the `indexer.xml` file generation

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

### Readme file

![](./images/4-4-0/readme.gif)

### GraphQl schema file

![](./images/4-4-0/graphql.gif)

### Data Patch

![](./images/5-0-0/1-data-patch.gif)

### Observer and declaration from the context menu

![](./images/5-0-0/2-observer.gif)

### events.xml

![](./images/5-0-0/3-events.gif)

## In editor generation of Plugin Methods

New plugin methods can be created from the context menu (generate...) or by pressing Ctrl(⌘)+N.

![](./images/1-0-0/10-in-editor-plugin.gif)
