### Getting Data Into NM

There are several ways to get data into National Map (NM).

* Drag and drop
* File open dialog
* URL typed into add data input control
* URL provided on when launching NM via the data_url parameter (how data is displayed when NM is launched from dat.gov.au)
* A URLEncoded JSON object that defines what layers to show via the vis_str parameter (how visualizations are shared from the share button)
* URL to a service that will return a JSON object that defines the layers to show via the vis_url parameter (coming in the near future)

### Data formats supported in NM

GeoJSON is the primary data format used in NM. Where possible other formats are converted to this for more consistent internal handling of data.

Other formats supported natively are:
* KML and KMZ with limitations
* CSV if there are lat and lon columns for geopositioning
* GPX
* TopoJSON
* CZML in 3D mode

Formats not natively supported are uploaded to a data conversion service to turn them into GeoJSON is they are not too large ( less than 1Mb).

### Data services supported in NM

NM works primarily with OGC WMS and WFS service interfaces.  The backends supported via these interfaces are:
* GeoServer
* ESRI
* Google Maps Engine
* MapInfo

We also have some limited supported for ESRI REST services.
