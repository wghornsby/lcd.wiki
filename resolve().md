Resolves a string reference to an object property value. 

### `any`resolve(`obj`obj, `str`ref`[`, `bool`toUpperCase`]`)

> |Arg|Description|
> |:--|:--|
> |**_obj_**|The object whose property value is desired.| 
> |**_ref_**|The property reference chain. See notes and examples below.| 
> |**_toUpperCase_**|Optional. Will convert returned property value to uppercase if it's a string.| 
>
> **Returns:** the property value of _obj_ as referenced by parsing _ref_.

### Notes
- _ref_ may be a property name (e.g. `"salary"`), a function name (e.g. `"manager()"`), or any combination separated by dots (e.g. `"manager().salary"`).
- A dot-delimited _ref_ works like regular JavaScript, to progress down through children object(s).   
- Unlike JavaScript, a "bad" reference (e.g. a reference to a null child) will not produce a run-time error; `resolve()` simply returns a null.

### Example
```javascript
var ceo = {"name":"Jo","salary":4000000};
var mgr = {"name":"Michael","salary":100000,"manager":function(){return ceo}};
var emp = {"name":"Bob","salary":40000,"manager":function(){return mgr}};
```
