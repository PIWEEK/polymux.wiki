## Input
The _polymux-input_ is used to create interactive controls for forms in order to accept data from the user.
```html
<polymux-input type="text" name="input" placeholder="Placeholder text" required disabled></polymux-input>
```
How a  _polymux-input_ works varies considerably depending on the value of its type attribute.

###Attributes
* **Type**: _optional_ The type of control to display. The default type is text, if this attribute is not specified. Possible values are:
    * Text: A single-line text field. _default_
    * Color: A color picker for specifying a color.
    * Email: A field for editing an e-mail address. The input value is validated to contain either the empty string or a single valid e-mail address before submitting.
    * Number: A control for entering a number.
    * Password: A single-line text field whose value is obscured.
    * Date:  A datepicker for entering a date.
    * Range:  A control for entering a number whose exact value is not important
    * Submit:  A button that submits the form.

* **Name** _optional_ Will set label over the field and the field name.
* **placeholder** _optional_ A hint to the user of what can be entered in the control.
* **required** _optional_ This attribute specifies that the user must fill in a value before submitting a form.
* **disabled** _optional_ Indicates that the form control is not available for interaction
