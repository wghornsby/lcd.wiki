Static method. Tests whether an array is empty.

### `bool`Array.isEmpty(`arr`_arr_)
> |Arg|Description|
> |:-- |:--|
> |**_arr_**|The array to test.|
> 
> **Returns:** true if _array_ is empty.

### Notes
- Also returns true if _array_ is null. 

### Example
```javascript
var a = [[1,2],3,[4,5,6],7];
var b = [];
var c = null;

log(Array.isEmpty(a)); // false
log(Array.isEmpty(b)); // true
log(Array.isEmpty(c)); // true
```