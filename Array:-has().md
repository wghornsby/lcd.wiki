Instance method. Tests whether the array contains the supplied element.

### `bool`.has(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**_e_**|The element to look for.|
> 
> **Returns:** true if _e_ is found.

### Example
```javascript
var obj = {"name":"George"};
var a = [1,5,obj];

log(a.has(5)); // true
log(a.has(obj)); // true
```