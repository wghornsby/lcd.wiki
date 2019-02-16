Filters an object array to include those matching a map of reference-value pairs.

### `arr`_arr_.filterBy(`obj`_refmap_)
> |Arg|Description|
> |:-- |:--|
> |**_refmap_**|Map of reference-value pairs.|
> 
> **Returns:** filtered array.

### Notes
- This function allows easy filtering of object arrays by referencing the objects' properties.
- _refmap_ is in the form `{'ref':value,'ref':value,..}` where `value` may be a single value or an array of values. 
- Each property reference in _refmap_ is evaluated using the [[resolve()]] function.
- An array of values indicates that any of those values is considered a match for that property.
- If more than one reference-value pair is provided in _refmap_, all property references must match for that object to be included in the filtered array.   

### Example
```javascript
class Dog {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}
var alpha = new Dog('Alpha', 7);
var bear = new Dog('Bear', 6);
var fluff = new Dog('Fluff', 1);
var ruff = new Dog('Ruff', 2);
var stuff = new Dog('Stuff', 2);
fluff.parent = alpha;
ruff.parent = bear;
stuff.parent = bear;
var puppies = [fluff, ruff, stuff], f;
f = puppies.filterBy({'name':'Fluff'});
// [fluff]
f = puppies.filterBy({'name':['Fluff','Ruff']});
// [fluff, ruff]
f = puppies.filterBy({'name':['Fluff','Ruff'],'parent.age':6});
// [ruff]
```