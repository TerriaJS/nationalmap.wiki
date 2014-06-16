# National Map Developers' Handbook

## Building

To build National Map, first pull it from GitHub, if you haven't already:

```
git clone https://github.com/NICTA/ausglobe.git
cd ausglobe
git submodule init
```

When you pull updates in the future, don't forget to update the Cesium submodule as well:

```
git submodule update
```

Install the dependencies using `npm`.  Note: on Windows 8+, this must be done as an administrator, for reasons that are not entirely clear to me.

```
npm install
npm install -g gulp
```

Next, build Cesium:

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
