Tests whether supplied argument is a function.

### `bool`Function.isFunction(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**e**|Element to test.|
> 
> **Returns:** True if _e_ is a function.

### Example
```javascript
var a = ['apple','banana','cherry'];
var b = (x) => x.length;
var c = function(x) {log(x)};

log(Function.isFunction(a)); // false
log(Function.isFunction(b)); // true
log(Function.isFunction(c)); // true
```