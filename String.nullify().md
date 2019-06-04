Obtain string value from supplied argument, converting empty string to `null`.

### `bool`String.nullify(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**e**|Element to convert to string.|
> 
> **Returns:** String value of `e`; if `e` is an empty string, `null` is the result.

### Example
```javascript
var a = 'Alpha';
var b = '';

log(String.nullify(a)); // 'Alpha'
log(String.nullify(b)); // null
```