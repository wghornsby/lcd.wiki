Searches array for value.

### `int`_arr_.findValue(`any`_value_)
> |Arg|Description|
> |:-- |:--|
> |**_value_**|The value to search for.|
> 
> **Returns:** Index location of _value_, if found; otherwise -1.

### Example
```javascript
var a = ["apple","banana","cherry"];
log(a.findValue("cherry")); // 2
log(a.findValue("orange")); // -1
```