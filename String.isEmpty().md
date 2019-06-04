Tests whether supplied element is empty.

### `bool`String.isEmpty(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**e**|Element to test.|
> 
> **Returns:** True if _e_ is an empty string (`""`) or `null`.

### Example
```javascript
var a = '';
var b = 'howdy';
var c = function(x) {log(x)};
var d = null;

log(String.isEmpty(a)); // true
log(String.isEmpty(b)); // false
log(String.isEmpty(c)); // false
log(String.isEmpty(d)); // true
```