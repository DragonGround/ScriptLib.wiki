# Referencing VisualElements
The JSX association with UI Toolkit VisualElement controls is in the ['jsx.d.ts' file in ScriptLib\definitions](https://github.com/DragonGround/ScriptLib/blob/main/definitions/jsx.d.ts)

To access the VisualElement, create a 'ref' reference to the Element, then typecast the ref.current.ve as here.

```typescript
const tfref = useRef<Dom>();

function onEvent(){
  const tf = tfref.current.ve as TextField;
  log(tf.text);
}

return <textfield ref={tfref} text="foo" />
```

* Button
* TextElement
* TextField
* SimpleList
* DropdownField
* [[VirtualList|Example---Control---List---VirtualList]]
...