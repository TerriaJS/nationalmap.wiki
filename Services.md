A start to describing how National Map (NM) services might work.  The high level goal is to provide a lightweight, flexible API that allows additional services to be provided in NM based on what the user has chosen to view.

## Services Collection

The default services are loaded at startup from a json file.  The container json object includes:
* name: this group of services
* nm_ext_type: must be 'services'
* services array: contains objects defined below

A service in NM consists of a json object that defines the service.  This includes:
* name: (text) required
* description: (text) optional
* url: (complete to carry out post or get sans data - end with =) required
* request: (POST|GET) default to POST

A json file may be optionally dragged onto the canvas to add additional services on the fly.

##Service Activation

For now, available services are shown in a dialog after clicking the 'Services' button in the Share dialog.

A user can select services by selecting one of the services (which also shows the description text)

Once a user selects a service a json object is sent to the service via the request protocol setting and NM waits for a json object to be returned providing html text for display as well as a layer (as described below) that the user can optionally choose to display.

##Service Operation

The service interface is very simple.  NM makes a request to the service and gets a response back.  NM has no other interaction with the service at this point.

###POST request
The service receives a form object at the url it provided.  The form contains:

* layers: an array of layers currently shown in NM.  Layers are define below
* version: version of API
* camera: camera extent the user is currently viewing
* image: a jpeg image of what the user is viewing

The service then responds with a json object containing:
* displayHtml: Simple html that will be shown in a dialog.  This should be concise and simple.  hrefs are allowed.  Any kind of scripting will be removed for security reasons.
* layer: a new layer that the user can add to their instance of National Map.

A layer consists of:
* name: text
* type: DATA|WMS|WFS
* proxy: whether the site needs a proxy or not
* url: url to display in NM

If the service fails in some way (e.g. 404, etc) that will be displayed by NM.

###GET request
Works the same as above except the request is passed as a urlencoded string appended to the service url.