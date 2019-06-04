Iterates through array and invokes a function for each item.

### _arr_.all(`fn`_fn_) 
> |Arg|Description|
> |:--|:--|
> |**_fn_**|Function to invoke for each item contained in _arr_.| 
> 
> **Returns:** nothing.

### Notes
- Like [[each()|Array.prototype.each()]], _fn_ is invoked in the form `fn(item, index)`; e.g. both the value of each item and its index are supplied to the function.
- The only difference between [[all()|Array.prototype.all()]] and [[each()|Array.prototype.each()]] is that the return value of the provided function is ignored, so there is no way to break out of the loop.

### Examples
```javascript
var array1 = ['a','b','c'];

array1.all((item, i) => log(item + "," + i));
// a,0
// b,1
// c,2
```

