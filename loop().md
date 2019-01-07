Shortcut for invoking a `setInterval`/`clearInterval` loop.

### `void`loop(`fn`_fn_`[`, `int`_ms_`]`)
> |Arg|Description|
> |:-- |:--|
> |**_fn_**|Function to invoke upon each iteration of the loop.|
> |**_ms_**|Optional. How often to iterate, in milliseconds.| 
> 
> **Returns:** nothing.

### Notes
- Code `fn` as function(exit), where _exit_ is a function to invoke to exit the loop (see example).
- If `ms` is not provided, the default is 1.

### Example
```javascript
var i = 0;
loop(function(exit) {
  log(i++);
  if (i > 10) exit();
})
```
