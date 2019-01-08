Filters an array by invoking a function against each item and retaining only those which return `true`. 

### `arr`filter(`arr`_arr_, `fn`_include_)

> |Arg|Description|
> |:--|:--|
> |**_arr_**|Array to filter.| 
> |**_include_**|Include function to invoke for each item in _arr_.| 
>
> **Returns:** filtered array.

### Notes
- Code _include_ as `function(item)` returning a boolean indicating whether that item should be included in the filtered array.
- _arr_ is not modified.

### Example
```javascript
var arr = [1,2,3,4,5,6,7,8,9];
var evens = filter(arr, function(n) {
  return (n%2 == 0); 
})
log(evens); // [2,4,6,8]
```
