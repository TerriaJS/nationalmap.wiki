This guide is for data custodians providing data that will be shown on NationalMap.

## Overview

TerriaJS, the software that drives NationalMap, can display data from a wide range of data sources. The key principles are:

* data is loaded directly from your data source into the user's web browser.
* metadata comes from your data source, but can be overridden in a data source configuration file.
* the better the metadata at your service end, the easier it is to display in NationalMap.

There are three main types:

* "web" services: 1 URL points to one data set served via a web service, such as WMS, WFS, ArcGIS MapServer, etc.
* "catalog group" services: 1 URL points to a collection of data sets, such as through WMS GetCapabilities or CKAN.
* "file" services: 1 URL points to a file which is completely downloaded into the browser by HTTP and then displayed.

## Getting a data set on to the NationalMap

There are three main paths for getting a data set on to the NationalMap:

* Add the data set to [data.gov.au](http://data.gov.au), following conventions defined below.  Such data sets will appear on the NationalMap in the Data.gov.au section of the Data Catalogue.
* Request that the data set be added to the curated National Data Sets section of the Data Catalogue.  The [Department of Communications](nationalmap@communications.gov.au) has final authority over what is shown in National Data Sets.
* Follow a state-specific process, described below, to add the data set to a state group in the Data Catalogue.

Whichever path you choose, the first step is try your data set in NationalMap and verify that it works well.  NationalMap makes it easy in most cases to try it new data sets without any involvement from the Department of Communications or the NationalMap administrators.

## Trying your data set in NationalMap

The easiest way to try a data set in NationalMap is via the "Add Data" feature.

![Add Data button](images/AddDataButton.png)

![Add Data button](images/AddDataPanel.png)