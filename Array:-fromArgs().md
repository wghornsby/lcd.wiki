Static method. Build an array of arguments supplied to enclosing function.

### `arr`Array.fromArgs(`arguments`_args_)
> |Arg|Description|
> |:-- |:--|
> |**_arr_**|Instance of `arguments`.|
> 
> **Returns:** flattened array.

### Notes
- Shortcut for `Array.prototype.slice.call(arguments)`.

### Example
```javascript
function Hello() {
  var args = Array.fromArgs(arguments);
  log(args.length);
  each(args, function(arg) {
    log(arg);
  })
}

Hello('apple','banana')
// 2
// apple
// banana

Hello()
// 0
```