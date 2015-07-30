# Deploying and building a copy of National Map

> If you run into problems, check [TerriaJS's Problems and Solutions](https://github.com/TerriaJS/terriajs/wiki/Problems-and-Solutions).

## Deploying National Map

Instructions are given for Ubuntu. Steps will be slightly different on other platforms.

### Install dependencies

#### Install Git

`sudo apt-get install -y git-core gdal-bin`
 
GDAL is a large geospatial conversion library used to provide server-side support for a wider range of spatial file types.

#### Install NodeJS

* On Ubuntu: `sudo apt-get install -y nodejs-legacy npm `
* On Windows, download and install the MSI from the npm web site.  
* On Mac OS X, install it via Homebrew.

#### Install Gulp
Gulp is the tool that builds National Map and TerriaJS. Install it system-wide, as administrator (Windows 8+) or sudu (Ubuntu / Mac OS X). See also: [Install npm packages globally without sudo on OS X and Linux](https://github.com/sindresorhus/guides/blob/master/npm-global-without-sudo.md).


```
sudo npm install -g gulp
```

### Build National Map

#### Get the NationalMap code from GitHub

```
git clone https://github.com/nicta/nationalmap.git
cd nationalmap
```

#### Install dependencies using npm:

```
npm install
```

#### Build NationalMap itself

```
gulp
```


To start the server, run:

```
npm start
```

You can access your instance at [[http://localhost:3001]] in a web browser.

## Updating Build

The following commands are what you would normally run to pull changes from GitHub and build them:

```
git pull --rebase
npm install
gulp
npm start
```

## Making changes

Want to start tweaking? Proceed to the [[Developers' Handbook]].