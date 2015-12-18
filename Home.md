![Image Alt](https://github.com/PIWEEK/polymux/blob/master/polymux-design/polymux.png)

# Polymux documentation
## Set of components and its status

### [Theming](Theming)
Application theme can be edited

### [Container](Container) _polymux-container_
A container is a content wrapper. It allows to set the basic structure.

### [Block](Block) _polymux-block_
A block is a section wrapper. It wraps a content section and allows to set a section structure. Its commonly used as a child of a [polymux-container](Container)

### [Dialog](Dialog) _polymux-dialog_
A floating container, similar to the [polymux-block](Block)

### [Navigation bar](Navigation Bar) _polymux-navigation-bar_
Its a special container that contains a navigation bar. It requires a ```tab``` child item
* **Tab** A child component of the navigation, it accepts a tab name and a link address

### Headers
Its a set of titles and subtitles in different sizes in order to create hierarchy. It should be able to be set in colors and weights.

### [Buttons](Buttons) _polymux-button_
A button can set its color and should have a link address.
States
* Normal: its normal status
* Focused: When hover
* Pressed: When the element is pressed
* Disabled: A disabled button

### [Paragraphs](Paragraphs) _polymux-paragraph_
A paragraph component can include text and link anywhere. Its the default component for text blocks.

### [Images](Image) _polymux-image_
Adds a simple image component. We can set our own image or use an image placeholder.

### [List](List) _polymux-list_
An unordered list component.
* **Item** A child component of the list

### [Form](Form) _polymux-form_
A form container for form fields. It can link to result pages

### [Input](Input) _polymux-input_
The _polymux-input_ is used to create interactive controls for forms in order to accept data from the user.

### [Checkbox](Checkbox) _polymux-checkbox_
A form component that can be turned on and off. The user can switch the state of the checkbox.

### [Switch](Switch) _polymux-switch_
Same as [polymux-checkbox](Checkbox), different layout. A form component that can be turned on and off. The user can switch the state of the checkbox.

### [Radio](Radio) _polymux-radio_
A radio button. Radio buttons that have the same value for the name attribute are in the same "radio button group"; only one radio button in a group can be selected at a time.

### [Radio](Radio) _polymux-radio_
A radio button. Radio buttons that have the same value for the name attribute are in the same "radio button group"; only one radio button in a group can be selected at a time.


### Progress bar
Shows a progress bar, its loading value should be editable

### [Notification](Notification) _polimux-notification_
A notification message component on the top of the screen. Is commonly used for flash messaging the users about the status of an action.

### [Logo](logo) _polimux-logo_
A component for logo or project title

### [Icon](Icon) _polymux-icon_
A component for displaying icons
