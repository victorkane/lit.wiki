## See [[Express quick start]] to get Express up and running on your system

## Project genesis 

* Executed express from parent directory to get basic scaffold

````
bash-3.2$ cd ..
bash-3.2$ express --version
2.3.11
bash-3.2$ express source
````

* Commit
  * https://github.com/victorkane/lit/commit/88921dc452f9b138fda36dd9ce412a7df5912194
* In my working copy root I ran `npm install` to install all dependencies into `node_modules` directory.

````
bash-3.2$ npm install
jade@0.12.1 ./node_modules/jade
connect@1.4.3 ./node_modules/express/node_modules/connect
mime@1.2.2 ./node_modules/express/node_modules/mime
qs@0.1.0 ./node_modules/express/node_modules/qs
express@2.3.11 ./node_modules/express
````

* I then include the `node_modules` directory in `.gitignore` and tested that express was working
  * https://github.com/victorkane/lit/commit/8b59b3983d25f50058d7e8260ec68c72c152238f
* I then merged in the express blog example to serve as functional scaffolding

From here on in, it's user story realization into analysis and design artifacts (see [[User Stories]]).
