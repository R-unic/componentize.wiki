# ComponentOptions
## Properties
### .UseTags: boolean
Whether or not to use the component's name as a CollectionService tag and track when the tag is added/removed. True by default.  
![example code](https://github.com/R-unic/componentize/assets/49625808/7c52b49d-f099-49c4-8042-b23b9cbe278d)  

# ComponentDef
![example code](https://github.com/R-unic/componentize/assets/49625808/056dd841-a253-4e0c-ae58-1e7f31b56dbe)  
![example code](https://github.com/R-unic/componentize/assets/49625808/3ada39da-a40c-4650-be28-6b8064722ded)  
## Methods
### :AddToJanitor<T>(object: T, methodName: (string | true)?, index: any?): T
Adds an object to the component's janitor, this is functionally the same as calling `self._janitor:Add()`.
### :Destroy(): nil
Destroys the janitor and cleans up all properties.

## Lifecycle Methods
### :Initialize(): nil
This method is called as soon as the component is attached to the instance.  
![example code](https://github.com/R-unic/componentize/assets/49625808/ff61dff0-144d-4281-8136-611ad39aa5f5)
### :Destroy(): nil
This does not replace the original destroy method, so you do NOT need to destroy or clean up the janitor if you define a `:Destroy()` method.  
![example code](https://github.com/R-unic/componentize/assets/49625808/fde551f8-a116-4e4f-a4bf-23169ebec27d)
### :Update(dt: number): nil
This method is a shortcut to RunService and uses Heartbeat on the server, and RenderStepped on the client.  
![example code](https://github.com/R-unic/componentize/assets/49625808/c1780282-763c-4eb5-b13c-b4b20ae3310c)

## Instance Event Methods
You can automatically create a callback for events on the attached instance. The event connection is also automatically added to the janitor. For example, say we have a component called `Lava` that is linked to a `Part`. Since `Part` has an event called `Touched`, we can create a method on our component class called `Event_Touched`. This works for any valid event on the instance. Here's an example:  
![example code](https://github.com/R-unic/componentize/assets/49625808/8959e67f-e525-4132-936e-e309f417937e)  

## Property Changed Methods
You can also create methods to listen to property changes using this format: `:PropertyChanged_PropertyName(): nil`. This would be functionally the same as `self.Instance:GetPropertyChangedSignal("PropertyName"):Connect(function() end)`. Here's an example:  
![example code](https://github.com/R-unic/componentize/assets/49625808/24f28a45-eddd-4428-a376-7e3a9434e069)