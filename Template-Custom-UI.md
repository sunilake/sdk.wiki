By default, the user interface (UI) for configuring a toolchain service is automatically generated based on the properties specified in the service's JSON schema. The default UI is very simple: properties of type string are rendered as text input fields, `Boolean value as checkboxes, and so on.

To override the default UI, the template author can provide a JSON file containing a custom UI. The custom UI format is essentially JSON Schema augmented with additional JSON Form properties. These additional properties control how the schema is rendered visually as input fields.

The best way to demonstrate this is with a walkthrough of the sections of a custom UI JSON file.

https://github.com/open-toolchain/sdk/wiki/Template-Custom-UI


