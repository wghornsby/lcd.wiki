For unit testing, to ensure that a calculated value equals what is expected, used in conjunction with `Console.assert()`.

### `bool`assert(`any`value, `any`expected`[`, `str`label`]`)

> |Arg|Description|
> |:--|:--|
> |**_value_**|The value (of any type) to be compared with _expected_.| 
> |**_expected_**|The expected value (of any type) to be compared with _value_.| 
> |**_label_**|Optional label to help identify result of test logged to console.| 
>
> **Returns:** result of comparison (true if equal). Intended as argument for `Console.assert()`.

### Notes
- Both _value_ and _expected_ are JSON-encoded for comparison. 

### Example
```javascript
console.assert(assert(ci, ['022030','Em7'], 'ci'));
```
