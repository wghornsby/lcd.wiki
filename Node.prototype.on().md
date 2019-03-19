Shortcut for `addEventListener()`.

### `Node`_node_.on(`string`_event_, `fn`_fn_)
> |Arg|Description|
> |:-- |:--|
> |**_event_**|Event type.|
> |**_fn_**|Callback function.|
> 
> **Returns:** Collection of nodes matching _sel_.

### Example
```html
<div class='abc'>First</div>
<div class='abc'>Second</div>
```
```javascript
var els = $$('.abc');
log(els.length); // 2
log(els[1].innerHTML); // Second
```