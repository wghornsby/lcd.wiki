Tests whether supplied argument is a string.

### `bool`String.isString(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**e**|Element to test.|
> 
> **Returns:** True if _e_ is a string.

### Example
```javascript
var a = ['apple','banana','cherry'];
var b = 'howdy';
var c = function(x) {log(x)};

log(Function.isFunction(a)); // false
log(Function.isFunction(b)); // true
log(Function.isFunction(c)); // false
```