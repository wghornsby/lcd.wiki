###### Categories: [[Testing|Core Functions#Testing]]

For unit testing, to ensure that a calculated value equals what is expected, used in conjunction with `Console.assert()`.

### `bool`assert(`any`value, `any`expected`[`, `str`cap`]`)

> |Arg|Description|
> |:--|:--|
> |**_value_**|The value (of any type) to be compared with _expected_.| 
> |**_expected_**|The expected value (of any type) to be compared with _value_.| 
> |**_cap_**|Optional. Result of the test is logged to console either with or without this identifying label.| 
>
> **Returns:** result of comparison (true if equal). Intended as argument for `Console.assert()`.

### Notes
- Both _value_ and _expected_ are JSON-encoded for comparison. 

### Example
```javascript
console.assert(assert(ci, ['022030','Em7'], 'ci'));
```
