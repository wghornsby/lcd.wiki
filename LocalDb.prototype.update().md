Updates row(s) in a LocalDb table.

### `obj`_db_.update(`str`_table_).values(`obj`_values_) 
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_values_**|Object of field name/value pairs to update row with.| 
> 
> **Returns:** single row (object) with updated value(s).

### _db_.update(`str`_table_).set(`fn`_setter_).where(`fn`_filter_)
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_setter_**|Setter function.| 
> |**_filter_**|Filter function.| 
> 
> **Returns:** nothing.

### Examples
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|1|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|

```javascript
row = db.update('PETS').values{'pet_id':3,'age':2}
// {'pet_id':3,'name':'Millie','type':'cat','age':2}
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
|3|Millie|cat|2|

```javascript
db.update('PETS').set(row => {row.age = row.age + 1}).where(row => (row.type == 'dog'));

rows = db.select('PETS').where(row => (row.age > 7));
// [{'pet_id':2,'name':'Dewey','type':'cat','age':8},
//  {'pet_id':4,'name':'Buttercup','type':'dog','age':12}]

rows = db.select('PETS').where(row => (row.age > 7 && row.type == 'cat'));
// [{'pet_id':8,'name':'Dewey','type':'cat','age':8}]

rows = db.select('PETS').where(row => (row.type == 'kangaroo'));
// []
```
