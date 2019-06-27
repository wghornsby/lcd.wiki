Retrieves row(s) from a LocalDb table.

### `obj`_db_.select(`str`_table_).pk(`int`_pk_) 
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_pk_**|Primary key value of row to retrieve.| 
> 
> **Returns:** single row (object), if exists.

### `arr`_db_.select(`str`_table_).where(`fn`_filter_)
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_filter_**|Filter function.| 
> 
> **Returns:** array of rows (objects) meeting the filter function criteria (may be empty).

### Notes
- Selecting by _pk_ (primary key) makes use of the primary index. Selecting by _filter_ iterates through all rows (similar to a "table scan").
- If _filter_ is not supplied in `.where()`, all rows will be selected.

### Examples
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|1|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|

```javascript
row = db.select('PETS').pk(3);  
// {'pet_id':3,'name':'Millie','type':'cat','age':1}

row = db.select('PETS').pk(14);
// null

rows = db.select('PETS').where(row => (row.age > 7));
// [
//  {'pet_id':2,'name':'Dewey','type':'cat','age':8},
//  {'pet_id':4,'name':'Buttercup','type':'dog','age':12}
// ]

rows = db.select('PETS').where(row => (row.age > 7 && row.type == 'cat'));
// [{'pet_id':8,'name':'Dewey','type':'cat','age':8}]

rows = db.select('PETS').where(row => (row.type == 'kangaroo'));
// []

rows = db.select('PETS').where();
// [
//  {'pet_id':1,'name':'Bear','type':'dog','age':5},
//  {'pet_id':2,'name':'Dewey','type':'cat','age':8},
//  {'pet_id':3,'name':'Millie','type':'cat','age':1},
//  {'pet_id':4,'name':'Buttercup','type':'dog','age':12},
//  {'pet_id':5,'name':'Pepper','type':'cat','age':6}
// ]
```
Sorting of the resultset may be accomplished using `sortBy()`.
```javascript
rows = db.select('PETS').where().sortBy('type,-age')
// [
//  {'pet_id':2,'name':'Dewey','type':'cat','age':8},
//  {'pet_id':5,'name':'Pepper','type':'cat','age':6},
//  {'pet_id':3,'name':'Millie','type':'cat','age':1},
//  {'pet_id':4,'name':'Buttercup','type':'dog','age':12},
//  {'pet_id':1,'name':'Bear','type':'dog','age':5}
// ]

```
