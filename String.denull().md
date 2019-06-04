Obtain string value from supplied argument, converting `null` to an empty string.

### `bool`String.denull(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**e**|Element to convert to string.|
> 
> **Returns:** String value of `e`; if `e` is null, an empty string `""` is the result.

### Example
```javascript
var a = 'Alpha';
var b = null;
var c = function(x) {log(x)};

log(String.denull(a)); // 'Alpha'
log(String.denull(b)); // ''
log(String.denull(c)); // ''
```