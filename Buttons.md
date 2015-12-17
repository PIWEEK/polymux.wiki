A button component is used for linking to other pages or dinamic actions like opening a dialog.

It can accepts two parameters:
* **title** _optional_: Sets the button name and title _defaul: title_
* **type** _optional_: Sets the button color
    * Default: primary-color
    * Success: It will show a success button
    * Warning: It will show a warning button
    * Error: It will show an error button
    * Disabled: Will show a disabled button. The button will not link or notify anywhere

Depending on the action required to the button it should accept more parameters:

### Linking
A button can be used for linking to other pages as with common links

```html
<polymux-button title="Test" type="success" link="index.html"></polymux-button>
```

* **link**: The link it leads to.

### Notifying elements
Some elements can accept notifications

**Notifying the [polimux-notification](polimux-notification) component**  

```html
<polymux-button title="Test" type="success" notify="polymux-notification" notify-message"Yeah!"></polymux-button>
```
* **notify**: The component it notifies to. Some elements accept a notification like the [polymux-notification](polymux-notification) components
* **notify-message** _optional_: An optional notification message that might be used by the component.
