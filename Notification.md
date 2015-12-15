A notification message component on the top of the screen. Is commonly used for flash messaging the users about the status of an action.

```html
<polymux-notification level="warning" display="visible">
```

A _polymux-notification_ component can accept two properties:
* **Level** _(optional)_: We can set different warning levels foir styling
  * Success: It will show the success notification
  * Warning: It will show the warning notification
  * Error: It will show the error notification

* **Display** _(optional)_: If set to _visible_ it will show the notification message on page load.

A _polymux-notification_ component can accept one method:
* **toggleNotification()**: It will show or hide the notification message.
