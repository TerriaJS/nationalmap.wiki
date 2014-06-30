A start to describing how NM services work.  The general goal is to provide a lightweight, flexible API that allows additional services to be provided in NM based on what the user has chosen to view.

The default services are loaded at startup from a json file.  The container json object includes:
* name: this group of services
* nm_ext_type: must be 'services'
* services array: contains objects defined below

A service in NM consists of a json object that defines the service.  This includes:
* name: (text) required
* description: (text) optional
* url: (complete to carry out post or get sans data - end with =) required
* request: (POST|GET) default to POST

