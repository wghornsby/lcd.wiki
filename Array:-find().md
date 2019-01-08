Instance and class method. Looks for supplied element in array and returns index if found.

### `int`.find(`any`_e_)
### `int`Array.find(`arr`arr, `any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**_e_**|The element to look for.|
> |**_arr_**|The array to search (in the class method form).|
> 
> **Returns:** index location if _e_ is found; -1 if not found.

### Notes
- In the class method form, `Array.find()` returns -1 if _arr_ is null or not an array, rather than causing a run-time error.

### Example
```javascript
var obj = {"name":"George"};
var a = [1,5,obj];

log(a.find(5)); // 1
log(a.find(obj)); // 2
log(a.find(4)); // -1

log(Array.find(a, obj)); // 2
log(Array.find(null, 1));  // -1
```