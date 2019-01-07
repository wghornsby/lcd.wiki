###### Categories: [[Shortcuts]]

Shortcut for invoking a `setTimeout` and, optionally, defining `this` context.

### `int`async(`fn`_fn_) 
### `int`async(`obj`_context_, `fn`_fn_)
> | Arg | Description |
> | :-- | :-- |
> | **_fn_** | Function to invoke asynchronously.| 
> | **_context_** | Optional. Object to assign `this` context.| 
> 
> **Returns:** the return value of `setTimeout` (timer reference).

### Notes
- `fn` is invoked after a `setTimeout` of 1 ms.

### Example
```javascript
my.working(1);
async(this, function() {
  this.table.load(my.lists.apps);
  document.title = 'Applications';
  my.working(0);
})
```
