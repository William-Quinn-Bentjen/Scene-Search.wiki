New filters can be created by making a new script and having it inherit from SceneSearch.Filters.SearchFilter
Override the Filter function and remove GameObjects from the input list to add functionality to the filter.
Because all filters are ScriptableObjects they will be displayed like a ScriptableObject which means the default inspector will show anything it normally would
Here’s an example simple of a filter coded in C# that can be created from the create asset menu, it has no functionality or options to change yet but that can be added later. 
***

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using SceneSearch.Filters
[CreateAssetMenu(fileName = "Example Filter", menuName = "Scene Search Filters/Standard/Example")] //Allows creation from menu
public class ExampleFilter : SceneSearch.Filters.SearchFilter
{
	public override void Filter(List<GameObject> input)  
	{
		//Filter logic goes here
	}
}
```
Here’s an example of the layer filter’s code. All the public fields are accessible through the inspector just like a ScriptableObject. The filter uses a for loop to remove GameObjects that don’t belong in the results.
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using SceneSearch.Filters
[CreateAssetMenu(fileName = "Layer Filter", menuName = "Scene Search Filters/Standard/Layer")]
        public class Layer : SearchFilter
        {
            public Utilities.IncludeOrExclude inclusivity;
            public UnityEngine.LayerMask layerMask;

            #region Functions
            public override void Filter(List<GameObject> input)
            {
                GameObject gameObject;
                bool include = inclusivity == Utilities.IncludeOrExclude.Include;
                for (int i = 0; i < input.Count;)
                {
                    gameObject = input[i];
                    if (gameObject == null)
                    {
                        input.RemoveAt(i); // remove
                    }
                    else
                    {
                        bool maskCheck = LayerMaskCheck(gameObject.layer);
                        // if part of layer is the same
                        if (include && maskCheck)
                        {
                            i++; // next 
                        }
                        // if not part of layer bool and layers not the same
                        else if (!include && !maskCheck)
                        {
                            i++; // next 
                        }
                        else
                        {
                            input.RemoveAt(i); // remove 
                        }
                    }
                }
            }
            bool LayerMaskCheck(int layer)
            {
                return layerMask == (layerMask | (1 << layer));
            }
            #endregion
}
```