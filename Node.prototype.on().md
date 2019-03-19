Shortcut for `addEventListener()`.

### `Node`_node_.on(`string`_event_, `fn`_fn_)
> |Arg|Description|
> |:-- |:--|
> |**_event_**|Event type.|
> |**_fn_**|Callback function.|
> 
> **Returns:** Self (_node_).

### Examples
```javascript
var div1 = $('.clickdiv1').on('click', div_onclick);
function div_onclick(event) {
  alert('click');
}
```
```javascript
class $Cell extends _Obj {
  onclick($cell) {}
  init(td) {
    this.td = td.on('click', () => this.onclick(this));
  }
}
```