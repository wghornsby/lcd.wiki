Instance method. Creates a wrapper function with the supplied arguments preset.

### `fn`.curry(`any`_arg_`[`, `any`_arg2_, `...]`)
> |Arg|Description|
> |:-- |:--|
> |**_arg_**|An argument to preset to the wrapped function.|
> 
> **Returns:** wrapped function.

### Notes
- Essentially a shortcut to native `.bind(undefined,arg,arg2,...)`.

### Example
```javascript
for (var i = 0; i < 10; i++) {
  anchor[i].on('click', edit.curry(i));
}
function edit(i) {
  // do something
}
```