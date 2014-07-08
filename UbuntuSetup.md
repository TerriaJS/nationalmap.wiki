# Ubuntu server setup instructions

## Installing Node and NPM

```
sudo apt-get update
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install nodejs
```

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
