Clones an object through JSON serialization/deserialization.

### `obj`jscopy(`obj`_e_)
> |Arg|Description|
> |:-- |:--|
> |**_e_**|Source object to clone.`|
> 
> **Returns:** Clone of _e_.

### Notes
- This function is a shortcut for `o => JSON.parse(JSON.stringify(o))`.

### Example
```javascript
var source = {'name':'Alpha',age:20};
var target = jscopy(source);

log(target); 
// {'name':'Alpha',age:20}
```