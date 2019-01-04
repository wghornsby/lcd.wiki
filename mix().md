Used to combine properties of one or more sources to a target object.

### `obj`mix(`obj`target, `obj`source`[`, `obj`source2, ...`]`)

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
