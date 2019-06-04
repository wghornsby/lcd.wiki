Shortcut for defining private properties (writable but non-enumerable) to an object.

### `obj`priv(`obj`_target_, `obj`_map_)

> |Arg|Description|
> |:--|:--|
> |**_target_**|The object to assign private properties to.| 
> |**_map_**|An object map of property name/values.| 
>
> **Returns:** _target_.

### Notes
- This function is a shortcut for invoking `Object.defineProperty(target, name, {value:value,writable:true}` for each name/value pair in _map_.

### Example
```javascript
var obj = {'public1':'Public value'};
priv(obj, {
  'priv1':'Private value 1',
  'priv2':'Private value 2'});

log(obj.public1);  // 'Public value'
log(obj.priv1);  // 'Private value 1'
log(obj.priv2);  // 'Private value 2'

log(js(obj));  // {'public1':'Public value'}
```
