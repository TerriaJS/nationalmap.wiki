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
To check that the server is running properly, open your browser and go to http://localhost:8080.

and make the following changes to JAVA_OPTS and JAVA_HOME
```
JAVA_OPTS="-Djava.awt.headless=true -server -Xmx8384m -Xms2048m -XX:SoftRefLRUPolicyMSPerMB=36000 -XX:MaxPermSize=2048m -XX:+UseParallelGC"

JAVA_HOME=/usr/lib/jvm/java-7-oracle/jre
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