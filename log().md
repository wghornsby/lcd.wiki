For unit testing, as a shortcut for `console.log()`.

### `void`log(`any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**_e_**|Thing to send to `console.log()`|
> 
> **Returns:** nothing.

### Notes
- If _e_ is an object or an array, it will be automatically JSON encoded.

### Example
```javascript
var a = [1,5,"apple"];

log('Howdy');  // Howdy
log(a);  // [1,5,"apple"]
```