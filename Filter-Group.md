Filter groups are a type of filter that holds other filters. When the filter function is called they call the filter function of all the filters in the group. They have the built in functionality to
* Add or remove filters.
* Add or remove groups.
* Prevent filters and groups from being added if they are already part of the group.
* Create a copy that contains references to the original filters so if one is changed they both are 
* Create a "Deep" copy that copies values from the original filters instead of referencing them so if the original is changed the copy keeps the values.
---

# Functions
### Filter
`Filter(List<GameObject> input)`
Calls the filter function on each search filter in the group.
### Deep Copy
### Add Search Filter
### Remove
### Contains