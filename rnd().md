Returns a random integer ranging from zero to provided maximum value.

### `int`rnd(`int`_max_)
> |Arg|Description|
> |:-- |:--|
> |**_max_**|Maximum value to return.|
> 
> **Returns:** Integer random number ranging from 0 to _max_.

### Notes
- This function is a shortcut for `i => Math.floor(Math.random() * Math.floor(max))`.

### Example
```javascript
log(rnd(5));  // 4
log(rnd(5));  // 5
log(rnd(5));  // 0
log(rnd(5));  // 5
log(rnd(5));  // 2
```