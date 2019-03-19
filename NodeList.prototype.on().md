Shortcut for `addEventListener()` for each Node in collection.

### `NodeList`_nodelist_.on(`string`_event_, `fn`_fn_)
> |Arg|Description|
> |:-- |:--|
> |**_event_**|Event type.|
> |**_fn_**|Callback function.|
> 
> **Returns:** Self (_nodelist_).

### Examples
```javascript
var divs = $$('.clickdiv').on('click', div_onclick);
function div_onclick(event) {
  alert('click');
}
```
