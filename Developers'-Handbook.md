# National Map Developers' Handbook

## Building

To build National Map, first pull it from GitHub, if you haven't already.  These steps only need to be done once, while the rest of the steps in this section can be repeated every time you pull.  If you want to contribute to National Map and do not yet have commit access to the main repo, you may want to [fork the repo](https://help.github.com/articles/fork-a-repo) using the GitHub UI, and then clone your fork instead of cloning the main repo.  

```
git clone https://github.com/NICTA/nationalmap.git
cd nationalmap
git submodule init
```

Update the Cesium submodule:

```
git submodule update
```

Install the dependencies using `npm`.  Note: on Windows 8+, this must be done as an administrator, or using sudo on ubuntu for the install -g command.  Instructions for installing node and npm on Ubuntu are [here](https://github.com/NICTA/nationalmap/wiki/Deploying-National-Map-on-a-Ubuntu-server).

```
npm install
npm install -g gulp
```

And finally, build National Map itself:

```
gulp
```

If you want to have the build automatically run as you update source files, run the following command in a terminal.  You can monitor the runtime output for errors in the build based on your changes.

```
gulp watch
```

And to start the National Map node.js server:

```
npm start
```

You can then connect to National Map at [[http://localhost:3001]].

The following commands are what you would normally run after updating from a branch:

```
npm install
git submodule update
gulp
npm start
```


## Release Build

If you want to make a minified release build use the commands:

```
npm install
git submodule update
gulp release
npm start
```


## Documentation

Documentation is automatically generated from the source via jdocs.  It will be place in the public/doc folder.  

It is still very early stages, so the documentation is rather minimal and referencing the source code is probably a better way to determine the best way to use the existing functionality.

You can click [here](http://nationalmap.nicta.com.au/doc/) to reference the documentation on the National Map site.

## Tests / Specs

The test suite is run by opening a web browser on [http://localhost:3001/SpecRunner.html](http://localhost:3001/SpecRunner.html).  The specs themselves are found in the `spec/` directory.

## Contributing

All code modifications should be made via GitHub pull requests.  Please do not commit code directly to `master`, even if GitHub allows you to do so.  Pull requests may be merged by anyone with commit access to the repo and who feels qualified to review the changes.  Developers should not merge their own pull requests.

Before merging a pull request:
* Verify the code builds successfully and there are no jshint warnings (run `gulp`).
* Check basic functionality of the map, such as enabling data sources in both 2D and 3D.
* Review the code itself for quality of implementation and consistency with coding conventions.  Until we have our own coding conventions, we can [use Cesium's](https://github.com/AnalyticalGraphicsInc/cesium/wiki/JavaScript-Coding-Conventions).

Reviewers are welcome to make minor edits to a pull request (e.g. fixing typos) before merging it.  If a reviewer makes larger changes, someone else - maybe the original author of the pull request - should take a look at the changes before the entire pull request is merged.

After you merge a pull request, delete the associated branch if you can.  You will see an option for this on the GitHub pull request page.

## Gulp Tasks

* `build` 

* default - Invoked by running gulp without any arguments, this task invokes the `build` and `lint` tasks.
* `build` - Builds Combines `src/viewer/main.js` and all of its dependencies into `public/build/ausglobe.js` and * `public/build/ausglobe.min.js`.  You should run this after modifying any files in the `src` folder.
* `build-cesium` - Builds and combines [Cesium](http://cesiumjs.org).  You will need a working Java environment to run this task.
* `lint` - Runs jshint on the files in the `src` folder and reports any problems.  Our [.jshintrc](https://github.com/NICTA/ausglobe/blob/master/src/.jshintrc) file is mostly just copied from Cesium at the moment, so suggested changes are welcome.
* `watch` - Watches for changes to files in the `src` and `public/cesium` folders, and automatically invokes `build` or `build-cesium`, respectively, when changes are detected.
* `docs` - Generates reference documentation for the files in the `src` folder.
* `test` - Invokes jasmine on the specs in the `public/specs` folder.