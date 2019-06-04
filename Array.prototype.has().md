Tests whether array contains supplied value.

### `bool`_arr_.has(`any`_value_)
> |Arg|Description|
> |:-- |:--|
> |**_value_**|The value to search for.|
> 
> **Returns:** True if _value_ is found.

### Example
```javascript
var a = ['apple','banana','cherry'];
log(a.has('cherry')); // true
log(a.has('orange')); // false
```