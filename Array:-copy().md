Static method. Makes a shallow copy of an array.

### `arr`Array.copy(`arr`_arr_)
> |Arg|Description|
> |:-- |:--|
> |**_arr_**|The source array to copy.|
> 
> **Returns:** Copy of _arr_.

### Notes
- The resultant copy is "shallow," e.g. any object items are not cloned.
- If _arr_ is null, `Array.copy()` returns null.

### Example
```javascript
var obj = {"name":"George"};
var a = [1,5,obj];

var b = Array.copy(a);
log(b); // [1,5,{"name":"George"}]

b[2].name = "Fred";
log(obj.name); // {"name":"Fred"} 
```