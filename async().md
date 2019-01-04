Shortcut for invoking a `setTimeout` and, optionally, defining `this` context.

### `int`async(`function`_fn_) 
### `int`async(`object`_context_, `function`_fn_)
> | Arg | Description |
> | :-- | :-- |
> | **_context_** | Object to assign `this` context.| 
> | **_fn_** | Function to invoke asynchronously.| 
> 
> **Returns:** int, the return value of `setTimeout` (timer reference).

### Example
```javascript
my.working(1);
async(this, function() {
  this.table.load(my.lists.apps);
  document.title = 'Applications';
  my.working(0);
})
```
