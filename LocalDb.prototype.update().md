Updates row(s) in a LocalDb table.

### `obj`_db_.update(`str`_table_).values(`obj`_values_) 
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_values_**|Object of field name/value pairs to update row with.| 
> 
> **Returns:** single row (object) with updated value(s).

### `obj`_db_.update(`str`_table_).set(`fn`_setter_).pk(`int`_pk_)
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_setter_**|Setter function.| 
> |**_pk_**|Primary key value of row to update.| 
> 
> **Returns:** single row (object) with updated value(s).

### `int`_db_.update(`str`_table_).set(`fn`_setter_).where(`fn`_filter_)
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_setter_**|Setter function.| 
> |**_filter_**|Filter function.| 
> 
> **Returns:** number of row(s) updated.

### Notes
- Updating by _values_ or _pk_ makes use of the primary index. Updating by _filter_ iterates through all rows to determine candidates (similar to a "table scan").
- _values_ must include the primary key field and value of the row to be updated (e.g. `{row_id:12}`).
- The _setter_ function passes in each row that survives the _filter_ function, allowing you to update the row as desired.
- If _filter_ is not supplied, all rows will have the _setter_ function applied.

### Examples
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|1|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|
```javascript
row = db.update('PETS').values({'age':2});
// throws "PK undefined"

row = db.update('PETS').values({'pet_id':3,'age':2});
// {'pet_id':3,'name':'Millie','type':'cat','age':2}
```
|pet_id|name|type|age||
|--:|:--|:--|--:|---|
|1|Bear|dog|5||
|2|Dewey|cat|8||
|3|Millie|cat|2|*updated*|
|4|Buttercup|dog|12||
|5|Pepper|cat|6||
```javascript
db.update('PETS').set(row => {row.age = row.age + 10}).where(row => (row.type == 'dog'));
```
|pet_id|name|type|age||
|--:|:--|:--|--:|---|
|1|Bear|dog|16|*updated*|
|2|Dewey|cat|8||
|3|Millie|cat|2||
|4|Buttercup|dog|22|*updated*|
|5|Pepper|cat|6||
#
By using a parameter-less `.where()` to update all rows, you can also add or remove columns, as in the examples below.
```javascript
db.update('PETS').set(row => {row.indoors = true}).where();
```
|pet_id|name|type|age|indoors||
|--:|:--|:--|--:|:--|:--|
|1|Bear|dog|16|true|*updated*|
|2|Dewey|cat|8|true|*updated*|
|3|Millie|cat|2|true|*updated*|
|4|Buttercup|dog|22|true|*updated*|
|5|Pepper|cat|6|true|*updated*|
```javascript
db.update('PETS').set(row => {delete row.type}).where();
```
|pet_id|name|age|indoors||
|--:|:--|--:|:--|:--|
|1|Bear|16|true|*updated*|
|2|Dewey|8|true|*updated*|
|3|Millie|2|true|*updated*|
|4|Buttercup|22|true|*updated*|
|5|Pepper|6|true|*updated*|




