Creates a new instance of an object, with copied properties from optional mixin objects.

### `obj`extend(`obj`_from_`[`, `obj`_mixin_, `...]`)

> |Arg|Description|
> |:--|:--|
> |**_from_**|The object to generate a new instance from.| 
> |**_mixin,..._**|Optional object(s) whose properties are copied to the new instance.| 
>
> **Returns:** new object with _from_ properties and _mixin_ properties (if supplied).

### Notes
- This is basically [[mix()]] except a new instance is created as a return value.
- Refer to [[mix()]] for details on how properties are copied.

### Example
```javascript
var f = {"name":"target"};
var m1 = {"name":"source","color":"blue","array":[1,2,3]};
var m2 = {"color":"red"};
var target = mix(f, m1, m2);
log(target);  // {"name":"target","color":"blue","array":[1,2,3]}
```
