Shortcut for invoking a `setTimeout` and, optionally, defining `this` context.

### `int`async(`fn`_fn_) 
### `int`async(`obj`_context_, `fn`_fn_)
> | Arg | Description |
> | :-- | :-- |
> | **_context_** | Object to assign `this` context.| 
> | **_fn_** | Function to invoke asynchronously.| 
> 
> **Returns:** the `int` return value of `setTimeout` (timer reference).

### Example
```javascript
my.working(1);
async(this, function() {
  this.table.load(my.lists.apps);
  document.title = 'Applications';
  my.working(0);
})
```
