Static method. Builds a copy of an array and extracts out any array elements.

### `arr`Array.flatten(`arr`_arr_)
> |Arg|Description|
> |:-- |:--|
> |**_arr_**|The array to flatten.|
> 
> **Returns:** flattened array.

### Notes
- Flattening is done one level deep.

### Example
```javascript
var a = [[1,2],3,[4,5,6],7];
log(flatten(a));
// [1,2,3,4,5,6,7];
```