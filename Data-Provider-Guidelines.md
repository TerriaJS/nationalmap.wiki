In order to work with your datasets we interface with various open standards.  Below is a description of the services we work with and for how to best integrate with National Map.

###Data services
National Map primarily gets the data it presents via image tiles.  These have the advantage of being easy to cache and display quickly and easily in the client.  

Please pay special attention to the caching section.  Properly caching tiles will allow your server to only have to make any tile just once.  Improper caching can quickly overload your server with requests from just a few users.

* [[WMS Services]]

We can also work WFS servers providing geojson data and data files although with more limited levels of support at this time.

* [[Datasets]]
* GeoJson Data Services

###Catalog services
While we can get the flat list of available datasets from your WMS/WFS server you can also provide more information and heirarchy in you data by using other resources.

* [[Initialization file]]
* [[CKAN Data Catalog]]


