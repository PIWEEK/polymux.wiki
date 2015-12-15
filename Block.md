A block is a section wrapper. It wraps a content section and allows to set a section structure. Its commonly used as a child of a [polymux-container](Container)

A default block element:
```html
<polymux-block title="Title" distribution="flex-start" direction="row">
  <!-- Hey, I am the content -->
</polymux-block>
```

A block element has three attributes:
* **Title**_(optional)_: The title of the section,
* **Distribution**_(optional)_: Sets the distribution of the elements inside the section
  * flex-start: All items will be aligned to the left _default_
  * Space-between: Items will grow to fit in all the item's space
  * flex-end: all items will be aligned to the left
* **direction**_(optional)_: The direction the child items will be displayed
  * row: Child items will be displayed one above the other _default_
  * column: Child items will be displayed in columns.