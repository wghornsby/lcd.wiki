Deletes row(s) from a LocalDb table.

### `int`_db_.delete(`str`_table_).pk(`int`_pk_) 
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_pk_**|Primary key value of row to delete.| 
> 
> **Returns:** Number of row(s) deleted (1 or 0).

### `int`_db_.delete(`str`_table_).where(`fn`_filter_)
> |Arg|Description|
> |:--|:--|
> |**_table_**|Name of table.| 
> |**_filter_**|Filter function.| 
> 
> **Returns:** Number of row(s) deleted.

### Notes
- Deleting by _pk_ (primary key) makes use of the primary index. Deleting by _filter_ iterates through all rows to determine candidates (similar to a "table scan").
- If _filter_ is not supplied in `.where()`, all rows will be deleted.

### Examples
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|3|Millie|cat|1|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|
```javascript
db.delete('PETS').pk(3)
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
|1|Bear|dog|5|
|2|Dewey|cat|8|
|4|Buttercup|dog|12|
|5|Pepper|cat|6|
```javascript
db.delete('PETS').where(row => (row.type == 'dog'));
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
|2|Dewey|cat|8|
|5|Pepper|cat|6|
```javascript
db.delete('PETS').where();
```
|pet_id|name|type|age|
|--:|:--|:--|--:|
