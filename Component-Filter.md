# Description
Filters based on what components are attached to a GameObject. 

---
# Settings
## Component 
Add a component here then click Add add the component to the filter's list of components. Above this is the list of components, to remove one click Remove on that component.
## Setting
Setting that determines how the filter will compare and remove results
* ### Matches
    GameObjects that have exactly the same number and type of components **aren't** filtered out.
* ### Includes All
    GameObjects that have all components listed but may have additional components **aren't** filtered out.
* ### Does Not Include Any
    GameObjects that don't include any of the components listed **aren't** filtered out.
* ### Includes One
    GameObjects that share only one of the components listed **aren't** filtered out.
* ### Includes One Or More
    GameObjects that have one or more of the components listed **aren't** filtered out
* ### Does Not Include One
    GameObjects that share all but one of the components listed **aren't** filtered out.