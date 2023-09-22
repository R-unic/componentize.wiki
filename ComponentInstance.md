# Properties
## .Instance: Instance
The instance attached to the component.  
![example code](https://github.com/R-unic/componentize/assets/49625808/9731daef-c1f8-4377-a6cc-5161d6288967)
## Attributes: { [string]: AttributeValue }
A modifiable record of attributes from the attached instance.
## ._janitor: Janitor
The janitor used to clean up the component.

# Methods
## .new(instance: Instance, def: ComponentDef): ComponentInstance
## :AddToJanitor<T>(object: T, methodName: (string | true)?, index: any?): T
Adds an object to the component's janitor, this is functionally the same as calling `self._janitor:Add()`.
## :Destroy(): nil
Destroys the janitor and cleans up all properties.