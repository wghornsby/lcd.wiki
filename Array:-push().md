Class method. Inserts an item as last element of an array.

### `arr`Array.push(`arr`_arr_, `any`_e_)
> |Arg|Description|
> |:-- |:--|
> |**_arr_**|The array to insert into.|
> |**_e_**|The element to insert.|
> 
> **Returns:** _arr_.

### Notes
- Only difference between this method and the native `.push()` is that `Array.push()` will initialize _arr_ to an empty array if it's null or undefined. 

### Example
```javascript
var a = null;
log(a); // null
Array.push(a, 1);
log(a); // [1];
Array.push(a, 2);
log(a); // [1,2];
```