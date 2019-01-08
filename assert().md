For unit testing, to enhance logging in conjunction with `console.assert()`

### `bool`assert(`any`_value_, `any`_expected_`[`, `str`_label_`]`)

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
