Obtain string value from supplied argument, converting `null` to an empty string.

### `obj`LocalDb.open(`string`_name_)
> |Arg|Description|
> |:-- |:--|
> |**name**|Name of LocalDb database to open.|
> 
> **Returns:** Instance of named LocalDb persisted in localStorage (if exists, else a new instance).

### Example
```javascript
var db = LocalDb.open('EmployeeDB-1.3');
```