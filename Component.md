# Methods
## .new(ComponentDef, options: ComponentOptions?): Component
Creates a "ComponentInstance manager" per-se.  
![example code](https://github.com/R-unic/componentize/assets/49625808/7f90d291-96fd-43cb-81f9-5694fc9c3f5f)
## .Load(module: ModuleScript): nil
Loads a ModuleScript as a component.  
![example code](https://github.com/R-unic/componentize/assets/49625808/07786351-8f12-4c70-a690-97c6c9940cb7)
## .LoadFolder(folder: Folder): nil
Loads every ModuleScript descendant in the given folder.  
![example code](https://github.com/R-unic/componentize/assets/49625808/1f48f5ea-da1c-48c3-9162-60115c496015)
## :Add(instance: Instance): ComponentInstance
Attaches the component to an instance.
![example code](https://github.com/R-unic/componentize/assets/49625808/a1bdf173-6093-41b3-8989-ed46440707d1)
## :Remove(instance: Instance): nil
Removes the component from an instance.
![example code](https://github.com/R-unic/componentize/assets/49625808/c9de5833-3c6c-4b84-840a-792729b8ffa7)
## :Find(instance: Instance): ComponentInstance?
Finds a component attached the given instance.
![example code](https://github.com/R-unic/componentize/assets/49625808/f7890f51-13f2-467b-abea-6dab564abb54)