For unit testing, as a shortcut and enhancement to `console.group()` and `console.groupEnd()`.

### `void`logg(`string`_caption_)
### `void`logg(`bool`_showElapsed_)
> |Arg|Description|
> |:-- |:--|
> |**_caption_**|To invoke `console.group()`.|
> |**_showElapsed_**|To invoke `console.groupEnd()` with optional elapsed time stats.|
> 
> **Returns:** nothing.

### Notes
- If _showElapsed_ is true, the elapsed runtime for the group will be logged to the console immediately before `console.groupEnd()`.
- _showElapsed_ may be omitted to indicate a close of the group without stats.
- Elapsed time stats can be performed across nested groups.

### Example
```javascript
logg('Employee update tests');
// several tests here
logg(1);  
```