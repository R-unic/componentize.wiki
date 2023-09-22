# Properties
## ._janitor: Janitor
The janitor used to clean up the component.
## .Instance: Instance
The instance attached to the component.
## Attributes: { [string]: AttributeValue }
A modifiable record of attributes from the attached instance.

# Methods
## .new(instance: Instance, def: ComponentDef): ComponentInstance
## :AddToJanitor<T>(object: T, methodName: (string | true)?, index: any?): T
Adds an object to the component's janitor, this is functionally the same as calling `self._janitor:Add()`.
## :Destroy(): nil
Destroys the janitor and cleans up all properties.

# Lifecycle Methods
## :Initialize(): nil
This method is called as soon as the component is attached to the instance.
## :Destroy(): nil
This does not replace the original destroy method, so you do NOT need to destroy or clean up the janitor if you define a `:Destroy()` method.
## :Update(dt: number): nil
This method is a shortcut to RunService and uses Heartbeat on the server, and RenderStepped on the client.