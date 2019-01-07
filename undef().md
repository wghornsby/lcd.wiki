Tests if a value is undefined.

### `bool`undef(`any`e)
> |Arg|Description|
> |:-- |:--|
> |**_e_**|Thing to test.|
> 
> **Returns:** true if _e_ is undefined.

### Notes
- `undef()` returns true only if _e_ is truly undefined (e.g., not just null).

### Example
```javascript
var o = {"a":1,"b":null}

log(undef(o));  // false
log(undef(o.a));  // false
log(undef(o.xxx));  // true (property doesn't exist)
log(undef(o.b));  // false (even though o.b is null)
```