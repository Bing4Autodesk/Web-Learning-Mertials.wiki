## Generator web project by Yeoman

### Yeoman contain 3 parts(Yo + Bower + Grunt):
1. Yo: we often use it to generate one initial project. It can create one web app, generate controller(view, module and so on) initialize directive for project;
2. Bower: we use it to manage javascript dependencies. It can download some dependent libraries from network and install them into corresponding directory folder. Of course, It can also uninstall dependent libraries from current project;
3. Grunt: we use it to preview, test and build current project;
4. Dependency: we need install nodejs & npm firstly.

### Create one new initial web app by Yo:
1. Install necessary dependent tools: `npm install -g grunt-cli bower yo generator-karma generator-angular`;
2. Create one new web app: `yo angular core`.

### Manage necessary dependent library(jQuery):
1. Install dependent library: `Bower install jQuery --save`;
2. Uninstall dependent library: `Bower uninstall jQuery --save`;
