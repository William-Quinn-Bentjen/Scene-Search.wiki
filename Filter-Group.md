# Description

Filter groups are a type of filter that holds other filters. When the filter function is called they call the filter function of all the filters in the group. They have the built in functionality to
* Add or remove filters.
* Add or remove groups.
* Prevent filters and groups from being added if they are already part of the group.
* Create a copy that contains references to the original filters so if one is changed they both are 
* Create a "Deep" copy that copies values from the original filters instead of referencing them so if the original is changed the copy keeps the values.
---
# Scripting Reference

---

## Properties and Fields

### Search Filters
```C#
public List<SearchFilter> searchFilters = new List<SearchFilter>()
```
Holds the search filters and groups contained by the group. It's hidden in the inspector because there is a custom inspector script for it.

---

## Functions

---

### Filter
```C#
public void Filter(List<GameObject> input)
``` 
Calls the filter function on each search filter in the group.

---

### Deep Copy
```C# 
public SearchFilter DeepCopy()
```
Returns a new search filter group which has a deep copy of the original group's filters.

---

### Add Search Filter
```C# 
public void AddSearchFilter(SearchFilter searchFilter)
```
Adds a search filter to the group if it isn't already a part of the group.

---

### Remove
```C# 
public void Remove(SearchFilter searchFilter)
```
Removes a search filter from the group or any subgroups
```C# 
public void Remove(SearchFilterGroup group)
```
Removes a filter group from the group or any subgroups

---

### Contains
```C# 
public bool Contains(SearchFilter searchFilter)
```
Checks if the group or a subgroup contains a search filter. 
```C# 
public bool Contains(SearchFilterGroup group)
```
Checks if the group or a subgroup contains a search group. 