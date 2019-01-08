Sorts an array using a function that converts each array item to a sortable primitive (e.g. a numeric value or string).

### `arr`sort(`arr`_arr_, `fn`_valfn_)

> |Arg|Description|
> |:--|:--|
> |**_arr_**|Array to sort.| 
> |**_valfn_**|Value function to invoke for each item in _arr_.| 
>
> **Returns:** instance of _arr_ (not a new object).

### Notes
- Code _valfn_ as `function(item)` returning a single "sort value" (numeric or string) by which that item will be sorted against all other items' sort values.  
- Sort is done in ascending order.

### Example
```javascript
var p1 = {"name":"Barbara","age":63};
var p2 = {"name":"Albert","age":82};
var p3 = {"name":"Chris","age":18};
var people = [p1,p2,p3];

sort(people, function(p) {return p.name})
log(people) 
// [{"name":"Albert","age":82},{"name":"Barbara","age":63},{"name":"Chris","age":18}]

sort(people, function(p) {return p.age})
log(people) 
// [{"name":"Chris","age":18},{"name":"Barbara","age":63},{"name":"Albert","age":82}]
```
