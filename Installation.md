### Clone Repository
The dev environment is setup to be run directly in a DNN instance under: `Portals\_default\Skins\[your theme name]`. Setup your empty Skin folder and clone our repo to that.

Alternatively, if you are not able to run this in a DNN instance, or don't want to run it in an instance, you can set it up as is, wherever you would like. To test your theme, you would run the packaging command, then install your theme package on your testing instance. 

We recommend running it directly in a DNN instance for full ease-of-use.


***

### Install Node
Node is a server framework that we use to keep track of all our dependencies and help run our scripts. Head over to [https://nodejs.org/en/](https://nodejs.org/en/) to find out how to install Node.

Once you have Node installed, load up the Node command prompt. This is where you will be running all commands for the environment.


***

### Install Yarn
Yarn is a package manager that we use to manage all our dependencies quickly and securely.

First make sure you have navigated to your project by running: `cd [project root]`

Then run: `npm install yarn` This will install Yarn for your project.

Optionally, you can run `npm install yarn -g` to install yarn globally, that way you don't have to install yarn each time for multiple dev instances.


***

### Install Dependencies
With Yarn installed, and the repo cloned, we can now use that package file.

Run: `yarn` or `yarn install`

This will read the package file and pull the necessary dependencies required for the environment.

NOTE: Yarn will notify you that Bootstrap is missing some dependencies. Please ignore this warning. Bootstrap 4 includes all it's dependencies in the "bundle" version that we use.

With all the dependencies installed and the repo cloned, your dev environment is ready to go!