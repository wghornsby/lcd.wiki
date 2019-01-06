Used to combine properties of one or more sources to a target object.

### `obj`mix(`obj`target, `obj`source`[`, `obj`source2, `...]`)

> |Arg|Description|
> |:--|:--|
> |**_target_**|The target object (where _source_ properties will be assigned).| 
> |**_source_**|Source object (whose properties are copied to _target_).| 
> |**_source2,..._**|Optional additional source objects to include.| 
>
> **Returns:** instance of _target_ (not a new object).

### Notes
- Only "own" properties of _source_ object(s) are copied (e.g. not those defined in the prototype chain.)
- If a _source_ property is already defined in _target_, it won't be copied. 
- Source object(s) are applied in order specified in argument list.

### Example
```javascript
var target = {"name":"target"};
var s1 = {"name":"source","color":"blue","array":[1,2,3]};
var s2 = {"color":"red"};

mix(target, s1, s2);
log(target);  // {"name":"target","color":"blue","array":[1,2,3]}
```
