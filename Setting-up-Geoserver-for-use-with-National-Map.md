This page needs a lot more detail...

In order to be accessible directly by National Map (without using a proxy), Geoserver must be configured to support [CORS](http://enable-cors.org/).  The most common way to do this is to install [CORS Filter](http://software.dzhuvinov.com/cors-filter-installation.html).

An alternative approach, thanks to Alexander Mason, is to add the necessary CORS headers with a Varnish reverse-proxy in front of the Geoserver.  That can be done by adding the following to `/etc/varnish/default.vcl`:

```
sub vcl_fetch {
    set beresp.http.Access-Control-Allow-Origin = "*";
    set beresp.http.Access-Control-Allow-Credentials = "true";
}
```
