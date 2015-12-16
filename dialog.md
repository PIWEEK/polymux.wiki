A dialog component is a lightbox on the top of the content. Is commonly used for advances options of a feature.

```html
<polymux-dialog display="visible" message="My message"></polymux-dialog>
```

A _polymux-dialog_ component can accept two properties:
* **Message** _(optional)_: We can set a default title message
* **Display** _(optional)_: If set to _visible_ it will show the notification message on page load.

### Loading _polymux-dialog_ from other components
A dialog component can be toggled from other components. It can receive notifications. This component accept the following parameters:

**Notify-message**: The message displayed in the notification.
