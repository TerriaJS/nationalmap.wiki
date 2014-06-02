AusGlobe is generally designed to be run within another server via a symbolic link to the public folder, but it may be run on its own in a simple node.js server.  To do this first you will need to install node.js and the the node package manager (npm).  Ubuntu install steps are listed below.  You can find installation methods for other operating systems on the web.

```
sudo apt-get update
sudo apt-get install -y python-software-properties python g++ make
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

Now that you have node and required libraries, you can get the rest of the dependencies via the node package manager.
```
cd ausglobe
npm install
git submodule init
git submodule update
gulp build-cesium
gulp
(wait until gulp finishes the default task, then ctrl-c or switch to another window)
npm start
```

Now you can run the server and should be able to start the server
```
npm start
```

Then open google-chrome or firefox and browse to [localhost:3001](http://localhost:3001)
You should now see the website being served locally.

## Setting up varnish as a proxy server

To serve on port 80 a proxy needs to go in front of the node server on 3001 as well as other data sources that are not [CORS](http://enable-cors.org/).  First install varnish
```
sudo apt-get install varnish
```

Then go to the proxy folder in ausglobe and run the install program
```
cd proxy
./run_install.sh
cd ..
```

and 

```
npm start
```

or to just keep it running

```
sudo npm install forever -g
./run_server.sh
```

## To rebuild the ausglobe.js source

The ausglobe.js plugin is generated from the src folder using a gulp script.  This will also generate docs from comments in the code and can be used to run tests (not yet working).
```
gulp
(wait until gulp finishes the default task, then ctrl-c or switch to another window)

```

If you need to install gulp.
```
sudo npm install -g gulp
```
