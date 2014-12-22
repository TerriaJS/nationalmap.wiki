##Install Java and Tomcat7
On ubuntu install the java and tomcat7 packages

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java7-installer
sudo apt-get install -y oracle-java7-set-default
```

Check that you have the correct java version installed.  It should be 1.7._xx.

```
java -version
```

Now install Tomcat

```
sudo apt-get install tomcat7
```

To check that the server is running properly, open your browser and go to http://localhost:8080.

##Tune up the Tomcat server
Edit the tomcat7 settings file

```
sudo nano /etc/default/tomcat7
```

Make the following changes to JAVA_OPTS and JAVA_HOME

```
JAVA_OPTS="-Djava.awt.headless=true -server -Xmx8384m -Xms2048m -XX:SoftRefLRUPolicyMSPerMB=36000 -XX:MaxPermSize=2048m -XX:+UseParallelGC"

JAVA_HOME=/usr/lib/jvm/java-7-oracle/jre
```

And restart your tomcat server

```
sudo /etc/init.d/tomcat7 restart
```

##Installing Geoserver

To install geoserver, go to http://geoserver.org/ and download the current stable web archive file to your home folder, unzip the file and copy geoserver.war to your home folder, and then copy that file to the tomcat installation as the desired name for the geoserver and restart.  For example to create a geoserver called my_new_server use the commands below.

```
sudo cp geoserver.war /var/lib/tomcat7/webapps/my_new_server.war
sudo /etc/init.d/tomcat7 restart
```

You should now be able to see a geoserver running at http://localhost:8080/my_new_server/ .  

The geoserver will contain the example datasets that ship with Geoserver.  Geoserver has good documentation available [here](http://docs.geoserver.org/stable/en/user/) to get you going on entering your data into your server instance.

##Caching Tiles
In order for your server to perform effectively we highly recommend that you cache the tile requests from National Map.  There are 2 primary ways to do this - either turning on the GeoWebCache that comes with Geoserver or running a proxy server in front of your geoserver.

The documentation for GeoWebCache is [here](http://docs.geoserver.org/stable/en/user/geowebcache/).  Mainly it consists of turning on direct integration in the caching defaults.

The other solution is to put a caching proxy in front of your geoserver instance.  This also has the benefit of being able to access your server on port 80 if you wish.  The two primary options we have worked with are [nginx](http://nginx.org/en/) and [varnish](https://www.varnish-cache.org/).  These are both available as packages on ubuntu.

###nginx

```
sudo apt-get install -y nginx
```


##Allowing NM to access your server

In order to be accessible directly by National Map (without using a proxy), Geoserver must be configured to support [CORS](http://enable-cors.org/).  The most common way to do this is to install [CORS Filter](http://software.dzhuvinov.com/cors-filter-installation.html).

An alternative approach, thanks to the AREMI team, is to add the necessary CORS headers with a Varnish reverse-proxy in front of the Geoserver.  That can be done by adding the following to `/etc/varnish/default.vcl`:

```
sub vcl_fetch {
    set beresp.http.Access-Control-Allow-Origin = "*";
    set beresp.http.Access-Control-Allow-Credentials = "true";
}
```

##Moving your Geoserver Instance


##Running your Geoserver on AWS

##Moving