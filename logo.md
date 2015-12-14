A simple logo its as simple as adding it to the file

Require the file
```html
<link rel="import" href="logo/logo.html">
```
And add the ```polymux-logo``` tag
```html
<polymux-logo project-name="polymux" image-url="image.svg"></polymux-logo>
```

A polymux-logo has two attributes:
* project-name: Your project name _default: "Project name"_
* image-url: A logo image url _optional_

## Example

A ```polymux-logo``` fits well into a [navigation bar](navigation bar)
```html
<polymux-navigation-bar distribution="space-between">
  <polymux-logo project-name="polymux"></polymux-logo>
  <nav>
    <polymux-tab tab-name="Discover"></polymux-tab>
    <polymux-tab tab-name="Projects" link="index.html"></polymux-tab>
    <polymux-tab tab-name="Profile" link="index.html"></polymux-tab>
  </nav>
</polymux-navigation-bar>