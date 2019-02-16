Sorts an object array by a comma-delimited reference list.

### `arr`_arr_.sortBy(`string`_refs_)
> |Arg|Description|
> |:-- |:--|
> |**_refs_**|Comma-delimited reference list to sort by.|
> 
> **Returns:** _arr_.

### Notes
- This function allows easy sorting of object arrays by referencing the objects' properties.
- Each property reference in _refs_ is evaluated using the [[resolve()]] function.
- References may be prefixed with a hyphen (-) to indicate a descending sort.
- Sorting is done in-place.

### Example
```javascript
class Dog {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  ageAsHuman:function() {
    return this.age * 7;
  }
}
var fido = new Dog('Fido', 4);
var alpha = new Dog('Alpha', 6);
var rover = new Dog('Rover', 4);
var dogs = [fido, alpha, rover]; 
dogs.sortBy('name'); 
// [alpha, fido, rover]
dogs.sortBy('-name'); 
// [rover, fido, alpha]
dogs.sortBy('ageAsHuman(), -name'); 
// [alpha, rover, fido]
```