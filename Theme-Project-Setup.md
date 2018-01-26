When you start a new theme project, you will need to edit the gulpfile.js with your project information.

```javascript
// gulpfile.js
var project       = '[project name]',
    author        = '[author]',
    company       = '[company]',
    url           = '[website]',
    email         = '[email]',
    description   = '[short description]';
```

After you've completed and saved the file, in the node command prompt within your root, you will need to run `gulp manifest`. This will take your information and populate the dnn-manifest file with the information provided.