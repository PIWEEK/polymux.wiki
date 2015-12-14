## Navigation bar

To create a navigation bar you should just add the following code
```html
<polymux-navigation-bar distribution="space-between"></polymux-navigation-bar>
```
Warning: A navigation bar does not work itself if it does not have any tab childs.
**Styling navigation bar**
By default will create a grid depending on the number of siblings. A Polymux navigation bar accepts one attributes:
* **distribution**:
    * flex-start: Align items to the left
    * space-between: Create a auto grid _default_
    * flex-end: align items to the right

## Tabs
A navigation bar child component to create links to areas of the web.
To add tabs to your navigation bar just should add a ```<polymux-tab></polymux-tab>``` child of the navigation bar.
```html
<polymux-navigation-bar distribution="space-between"></polymux-navigation-bar>
  <nav>
      <polymux-tab tab-name="Discover"></polymux-tab>
      <polymux-tab tab-name="Projects" link="index.html"></polymux-tab>
      <polymux-tab tab-name="Profile" link="index.html"></polymux-tab>
  </nav>
</polymux-navigation-bar>
```
A Polymux tab accepts two attributes:
* **tab-name**: The name and the title of the link
* **link**: Where it links. _default: index.html_

## Example
An simple navigation bar
```html
<polymux-navigation-bar distribution="space-between"></polymux-navigation-bar>
  <nav>
    <polymux-tab tab-name="Home" link="index.html"></polymux-tab>
    <polymux-tab tab-name="Polymux" link="index.html"></polymux-tab>
  </nav>
</polymux-navigation-bar>
```

An example navigation bar including a [logo](logo) component
```html
<polymux-navigation-bar distribution="space-between"></polymux-navigation-bar>
  <polymux-logo project-name="polymux" image-url="image.svg"></polymux-logo>
  <nav>
    <polymux-tab tab-name="Home" link="index.html"></polymux-tab>
    <polymux-tab tab-name="Polymux" link="index.html"></polymux-tab>
  </nav>
</polymux-navigation-bar>
```