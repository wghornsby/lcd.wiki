Iterates through a collection and invokes a function for each item, with an optional `this` context.

### `any`each(`any`_items_, `fn`_fn_) 
### `any`each(`any`_items_, `obj`_context_, `fn`_fn_)
> |Arg|Description|
> |:--|:--|
> |**_items_**|Collection to iterate through.| 
> |**_fn_**|Function to invoke for each item contained in _items_.| 
> |**_context_**|Optional. Object to assign `this` context.| 
> 
> **Returns:** the return value of `fn`, if the loop was broken (see below).

### Notes
- _items_ may be either an array or a "map" (object of properties).
- If _items_ is an object (map), `each()` will iterate through each non-function property value.  
- _fn_ is invoked in the form `fn(item, index)`; e.g. both the value of each item and its index in the _items_ collection are supplied to the function.
- If _items_ is an array, the index supplied to _fn_ is the item's integer position in the array.
- If _items_ is an object (map), the index supplied to _fn_ is the item's property name.
- _fn_ can "break out" of the `each()` loop by returning a value, which will be the return value of `each()`.

### Examples
```javascript
var array = ['a','b','c'];

each(array, function(item, i) {
  log(item + "," + i);
})
// "a,1"
// "b,2"
// "c,3"
```
```javascript
var map = {"make":"Ford","color":"red","age":10};

each(map, function(item, i) {
  log(item + "," + i);
})
// "Ford,make"
// "red,color"
// "10,age"
```
```javascript
var array = ['a','b','c','d','e','f'];

var found = each(array, function(item, i) {
  if (item == 'd') {
    return i; // item found; break from loop and pass back index
  }
})
log(found) // 3
```
```javascript
var me = {
  find:function(recs) { 
    return each(recs, this, function(rec, i) {
      if (this.matches(rec)) {
        return rec;
      }
    })
  },
  matches:function(rec) {
    return rec.name == this.name;
  },
  name:"Bob"
}
```
