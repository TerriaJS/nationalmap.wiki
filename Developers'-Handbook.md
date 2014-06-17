# National Map Developers' Handbook

## Building

To build National Map, first pull it from GitHub, if you haven't already.  These steps only need to be done once, while the rest of the steps in this section can be repeated every time you pull.

```
git clone https://github.com/NICTA/ausglobe.git
cd ausglobe
git submodule init
```

Update the Cesium submodule:

```
git submodule update
```

Install the dependencies using `npm`.  Note: on Windows 8+, this must be done as an administrator, for reasons that are not entirely clear to me.

```
npm install
npm install -g gulp
```

Next, build [Cesium](http://cesiumjs.org):

```
gulp build-cesium
```

And finally, build National Map itself:

```
gulp
```

And start the National Map node.js server:

```
npm start
```

You can then connect to National Map at [[http://localhost:3001]].
