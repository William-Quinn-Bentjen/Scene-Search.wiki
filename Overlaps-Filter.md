# Description
Filters based on if an active Collider is touching and/or a transform is within a collider. Colliders marked as triggers can be included or excluded from the search with the trigger interaction option. 

---
# Settings
## Inclusivity
**Include** or **Exclude** results that match the search settings 
## Check For Transforms
If enabled checks for transforms who's position overlaps the search collider
## Exclude Casting Collider
If enabled will exclude the collider used to preform the search from the results
## Trigger Interaction 
Sets [QueryTriggerInteraction](https://docs.unity3d.com/ScriptReference/QueryTriggerInteraction.html) for the search 
## Collider
The collider that will be checked for overlapping GameObjects
