## Generator web project by Yeoman

### Yeoman contain 3 parts(Yo + Bower + Grunt + Npm):
1. Yo: we often use it to generate one initial project. It can create one web app, generate controller(view, module and so on) initialize directive for project;
2. Bower: we use it to manage javascript dependencies. It can download some dependent libraries from network and install them into corresponding directory folder. Of course, It can also uninstall dependent libraries from current project;
3. Grunt: we use it to preview, test and build current project;
4. Dependency: we need install nodejs & npm firstly.

### Create one new initial web app by Yo:
1. Install necessary dependent tools: `npm install -g grunt-cli bower yo generator-karma generator-angular`;
2. Create one new web app: `yo angular core`.

### Manage necessary dependent library(font-end) by Bower:
1. Install dependent library: `Bower install jQuery --save`;
2. Install specified version library: `Bower install jQuery#1.7.2 --save` ;
3. Update specified library: `Bower update jQuery --save` ;
4. Uninstall dependent library: `Bower uninstall jQuery --save`;
5. Check dependent libraries: `Bower list`;
6. Check information of dependent library: `Bower lookup jQuery or Bower info jQuery#<version>` ;
7. Publish our own library package:
   * We should make our library package managed by git;
   * Create our own component.json(similar to package.json) in the root directory of our repository;
   * For example(jQuery.Message):
     component.json as following:
     `{`
	`"name": "jQuery.Message",`
	`"version": "1.0.0",`
	`"main": [`
		`"./lib/jQuery.Message-min.js",`
		`"./lib/jQuery.Message.js"`
	`],`
	`"dependencies": {},`
	`"readmeFilename": "README.md",`
	`"_id": "jQuery.Message@1.0.0",`
	`"description": "Web message dialog implementation by jQuery.Message.js",`
	`"repository": {`
		`"type": "git", www.2cto.com`
		`"url": "git://github.com/Bing4Autodesk/jQuery.Message.git"`
	`}`
    `}`

    dependencies section:
    `"devDependencies": {`
	`"jQuery": "2.0.1"`
     `}`
    * Push component.json to git repository;
    * Register this component: 
      `Bower register jQuery.Message git://github.com/Bing4Autodesk/jQuery.Message.git` ;
    * We can use Bower to manage this self-defined library.
8. Modify the directory of dependent libraries:
   We can update the .bowerrc file to specify the path of dependent libraries, for example we can use app/libs instead of bower_components to make the dependent libraries recorded in bower.json be downloaded into app/libs.

### Manage necessary dependent library(back-end) By Npm:
1. We often use Npm install some dependent libraries(the run-time of these libraries is Nodejs) and install some necessary project building tools such as Bower;
2. The necessary dependent libraries are recorded in package.json;
3. Frequently used commands of Npm:
   * Install dependent package: `npm install <name>` ;
   * Install global dependent package: `npm install <name> -g` ;
   * Install dependent package and save it into package.json: `npm install <name> --save` ;
   * Install all dependent packages saved in package.json: `npm install` ;
   * Create an initialize package.json: `npm init` ;
   * Remove specified package: `npm remove <name>` ;
   * Update specified package: `npm update <name>` ;
   * List information of all installed dependent package: `npm ls` ;
   * Check the installation path of current dependent packages: `npm root` ;
   * Check the installation path of global dependent packages: `npm root -g` ;
   * Help command: `npm help <command name>` .