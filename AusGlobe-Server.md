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
```

Now you can run the server and should be able to start the server
```
npm start
```

Then open google-chrome or firefox and browse to [localhost:3000/AusGlobe.html](http://localhost:3000/AusGlobe.html)
You should now see the website being served locally.

## To rebuild the ausglobe.js source

The ausglobe.js plugin is generated from the src folder using a grunt script.  This will also generate docs from comments in the code and can be used to run tests (not yet working).
```
grunt
```

If you need to install grunt.
```
sudo npm install -g grunt-cli
```

## To build cesium

The project comes with the current build of cesium.  If you want to make changes to cesium you can either clone or fork the cesium project at github.com.  If you want to contribute back you should fork the repository.

From the AusGlobe project folder call:
```
git clone https://github.com/your_name/cesium.git
```

NOTE: To host on public server see varnish files in the proxy folder.  This provides
access via port 80 as well as reverse proxy for WFS/WMS services