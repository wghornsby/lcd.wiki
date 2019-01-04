Used to combine properties of one or more sources to a target object.

#### `object`mix(`object`target, `object`source`[`, `object`source2, `object`source3, ...`]`)

> |Arg|Description|
> |:--|:--|
> |**_target_**|| 
> |**_source_**|| 
> |**_source2, ..._**|Optional. | 
>
> **Returns:** object.

Note that both _value_ and _expected_ are JSON-encoded for comparison. 

### Example
```javascript
console.assert(assert(ci, ['022030','Em7'], 'ci'));
```
