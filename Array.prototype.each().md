Iterates through array and invokes a function for each item.

### `any`_arr_.each(`fn`_fn_) 
> |Arg|Description|
> |:--|:--|
> |**_fn_**|Function to invoke for each item contained in _arr_.| 
> 
> **Returns:** the return value of `fn`, if the loop was broken (see below).

### Notes
- _fn_ is invoked in the form `fn(item, index)`; e.g. both the value of each item and its index are supplied to the function.
- _fn_ can break out of the [[each()|Array.prototype.each()]] loop by returning a value, which will be the return value of [[each()|Array.prototype.each()]].
- To invoke a function for every item regardless of return value (no break out), use [[all()|Array.prototype.all()]].

### Examples
```javascript
var array1 = ['a','b','c'];

array1.each((item, i) => log(item + "," + i));
// a,0
// b,1
// c,2
```
```javascript
var array2 = ['a','b','c','d','e','f'];

var found = array2.each(function(item, i) {
  if (item == 'd') {
    return i; // item found; break from loop and pass back index
  }
})
log(found) // 3
```