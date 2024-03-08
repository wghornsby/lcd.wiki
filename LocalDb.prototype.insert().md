Insert row(s) into a LocalDb table.

### `obj`_db_.insert(`str`_table_).values(`obj`_row_) 
### `obj`_db_.insert(`str`_table_).values(`arr`_rows_) 
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_values_**|Object of field name/value pairs (row) to insert, or an array of rows.| 
> 
> **Returns:** single row (object) last inserted.

### Notes
- The primary key field defined for the table is applied to _values_ with the next auto-incremented value. If the primary key is already defined, its value will be ignored (over-written).

### Examples
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
```javascript
row = db.insert('PETS').values({'name':'Millie','type':'cat','age':2});
// {'pet_id':3,'name':'Millie','type':'cat','age':2}
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|2|
```javascript
row = db.insert('PETS').values([
  {'name':'Buttercup','type':'dog','age':12},
  {'name':'Pepper','type':'cat','age':6}
]);
// {'pet_id':5,'name':'Pepper','type':'cat','age':6}
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|1|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|