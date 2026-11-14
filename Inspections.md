## Inspections

### Inspections in editable Magento directories

Magento source directories such as `app/code`, `app/design`, and `lib/web`, as well as directories explicitly marked as Magento content roots, can be indexed as library content. In 2026.3.6, inspections run for writable non-PHP files in those directories when inside project content, even if Reader Mode previously skipped them. The plugin resets a stored skip-inspections level on writable files in those directories once per project, including manually set levels, and also resets it when a directory is marked as a Magento content root. You can then set your preferred inspection level again.

The `di.xml` type inspection checks real class names containing `Factory` in a class name or namespace correctly. It does not treat a missing class as present merely because removing `Factory` from the middle matches another class.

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

### Plugin duplication inspection in the scope of di.xml

This inspection highlights possible accidental plugin duplication. A Plugin name must be unique. In case if overriding is wanted, the best practice is to disable the original plugin and give a unique name to the current plugin.

![](./images/1-0-0/12-plugin-duplication-inspection.gif)

### Observer duplication inspection in the scope of events.xml

Inspection for observer declaration records, similar to plugin inspection.

![](./images/1-0-0/13-observer-duplication-inspection.gif)

### GraphQL resolver inspection in the scope of PHP class (Requires GraphQLJS plugin)

If a class is configured in `schema.GraphQLs` as a resolver, it should implement one of the resolver interfaces.

![](./images/1-0-0/14-resolver-inspection.gif) 

### Cacheable false in the scope of the default layout

This inspection highlights the `cacheable` attribute which is set to be false in default.xml as that can make the whole site uncacheable.

![](./images/1-0-0/15-cacheable-false-inspection.gif)

### Module declaration in the scope of the module.xml and registration.php

Inspection checks whether the name of the module declared in `app/code` reflect the folder structure.

![](./images/1-0-1/4-module-declaration-module-xml.gif)
![](./images/1-0-1/6-module-declaration-registration-php.gif)

### GraphQL resolver in the scope of a schema file

Inspection checks whether resolvers declared in schema implement resolver interfaces.

![](./images/1-0-1/7-schema-resolver-inspection.gif)

### ACL resource inspection
Inspection check ACL resource with a unique identifier to have a `title` attribute.

![](./images/2-0-0/acl-inspection-min.gif)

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

### Config Scope directory inspection

![](./images/5-0-0/4-scope.png)
