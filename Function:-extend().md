Instance method. Creates a wrapper function allowing modifications to how the original function is invoked. 

### `fn`.extend(`any`_fn`_process_)
> |Arg|Description|
> |:-- |:--|
> |**_process_**|Function to modify behavior of original function (see below for more details.)|
> 
> **Returns:** wrapper function to invoke _process_.

### Notes
- Code _process_ as `function(origfn, arg1, arg2,...)`.
- The first arg of _process_ (origfn) is a reference to the original function.
- The second and remaining arg(s) of _process_ define the arguments of the wrapper function.

### Examples
```javascript
parent.add = function(x, y) {
  return x + y;
}
child.add = parent.add.extend(function(origfn, x, y, z) {  
// first arg (origfn) is reference to original function
// remaining args (x, y, z) define the signature of the wrapper function (child.add)
// so to invoke child.add, we will pass 3 arguments
  return origfn(origfn(x, y), z);
})

log(parent.add(1, 2)); // 3
log(child.add(1, 2, 3)); // 6
```
```javascript
Menu = {
  get:function(isBreakfast) {
    return (isBreakfast) ? 'Eggs' : 'Burger';
  }
}
FastFoodMenu = {
  get:Menu.get.extend(function(origfn, isBreakfast) {
    return 'Mc' + origfn(isBreakfast);
  })
}

log(Menu.get(0)); // Burger
log(Menu.get(1)); // Eggs
log(FastFoodMenu.get(0)); // McBurger
log(FastFoodMenu.get(1)); // McEggs
```