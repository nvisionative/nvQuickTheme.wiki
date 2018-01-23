When you start a new theme project, you will need to edit a few files to insert your project name.

```javascript
// gulpfile.js
var project = '[your project name]';
```

```html
<!-- dnn-manifest.dnn -->
<!-- you'll need to go through and edit these items with your information -->
<package name="nvisionative.nvquicktheme" type="Skin" version="0.9.0">
      <friendlyName>nvQuickTheme</friendlyName>
      <description>A Bootstrap 4 DNN Framework</description>
      <iconFile>MyIcon.png</iconFile>
      <owner>
        <name>nvisionative</name>
        <organization>nvisionative</organization>
        <url>www.nvisionative.com</url>
        <email>support@nvisionative.com</email>
      </owner>

<!-- beyond this point you'll need to replace any instance of 'nvQuickTheme' with whatever the name of your project is -->
```