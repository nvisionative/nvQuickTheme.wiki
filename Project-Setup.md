When you start a new theme project, you will need to edit **project-details.json** with your project information.

```json
// project-details.json
{
	"project": "[project name]",
	"version": "[version]",
	"author": "[author]",
	"company": "[company]",
	"url": "[website]",
	"email": "[email]",
	"description": "[short description]"
}
```

Make sure you use html codes for any symbols used in these variables. After you've completed and saved the file, in the node command prompt within your root, you will need to run `gulp build`. This will take your information and populate the DNN manifest file with the information provided, as well as populate your containers to the correct folders.