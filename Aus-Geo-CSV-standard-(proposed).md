This is an open standard for publishing point or administrative region geospatial data in CSV format to data.gov.au. Datasets in this format can be displayed on National Map, but will be useful for other purposes too.

Datasets with line feature or explicit polygons (instead of references to standard polygon boundaries) are not covered by this standard, and should be provided as GeoJSON.

In this document:

* "Recommended": The best field name for maximum reusability. Supported by Terria (the software that runs National Map).
* "Accepted": A field name which is reasonable reusable. Generally supported by Terria.
* "Discouraged": A field name which is ambiguous or not intuitive to a wide audience, but may be commonly used due to existing software. Possibly supported by Terria but may be discontinued.
* "Avoid": A field name or format which harms reusability and should be avoided. It will not be supported by Terria.

**Status: work in progress, comments welcome.**

## General recommendations

Geospatial fields SHOULD be provided after all other fields.

## Tags
In data.gov.au, datasets that conform to this standard SHOULD be tagged "aus-geo-csv". The dataset MUST NOT contain CSV files that do not conform (but may contain other non-CSV files).

## Fields

###Quick summary
Tables should look like one of these:

```
ID,Population,au:lga,au:state
1,100600,Melbourne,VIC
```
or

```
ID,Population,au:postcode,au:state
1,28000,3000,VIC
```

or

```
ID,Name,lat,lon
1,Bacchus Marsh Airport,-37.7313,144.4212
```


EITHER a latitude/longitude pair, OR one or more of the following fields should be provided.

### Latitude/longitude

* Preferred field names: `lat`, `lon` [the only format currently supported]
* Accepted field names: `latitude`, `longitude`; `lat`, `lng`
* Discouraged: `x`, `y`; 
* Avoid: `WKT` (single column with data in `POINT(-37.8 144.9)` format); `easting`, `northing`

Each MUST be a number in decimal degrees (EPSG:4326). Numbers SHOULD NOT be enclosed in double quotes.

*KM: If translating from a native geospatial format to CSV users are likely to use GDAL's `ogr2ogr` in some fashion, which typically translates point data to one of two formats.*

AS_XY
```
X,Y,STOPID,STOPNUMBER,STATUS
115.78747111111112,-31.915885,7531,19318,Active
```

AS_WKT
```
WKT,STOPID,STOPNUMBER,STATUS
"POINT (115.78747111111112 -31.915885)",7531,19318,Active
```

You may want to encourage users to simply rename the attributes in the first instance. WKT would be worth supporting though, IMHO - particularly if you plan to support line or polygon data as CSV one day.

*NB: Geometry fields are included before all other fields by default.*
*c.f. http://www.gdal.org/drv_csv.html*

*KM: An additional consideration - when handling more complex spatial datasets as CSV it is possible to include a VRT file (GDAL ViRTual Driver - http://www.gdal.org/gdal_vrttut.html) as an XML blob containing the geom type, projection, geom format, and the schema (name and type [integer, real, string, ...]).*

*More info: https://support.google.com/mapsengine/answer/3067502?hl=en*

### Postcode

A four digit postcode.

* Preferred field name: `au:postcode`
* Acceptable field names: `postcode`
* Discouraged: `poa`

For greater precision, additional fields `suburb` and `state` MAY be provided. For example: `postcode` 3068, `suburb` Clifton Hill, `state` VIC.

### Local Government Area
#### By name
* Preferred field name: `au:lga`
* Acceptable field names: `lga`

The contents MUST be the short form of the LGA name, with no "City of", "Council" etc. For example: "Melbourne", "Greater Geelong". It SHOULD be capitalised like this. 

A separate state column MUST be provided, as LGA names are not unique across states. A separate `au:lga_code` column SHOULD be provided.

#### By ID
* Preferred field name: `au:lga_code`
* Acceptable field name: `lga_code`

This MUST be the 5 digit code [described by the ABS](http://www.abs.gov.au/AUSSTATS/abs@.nsf/DetailsPage/1270.0.55.003July%202011). For example, Brisbane is 31000. Complete lists are available [here](http://www.abs.gov.au/AUSSTATS/abs@.nsf/DetailsPage/1270.0.55.003July%202011).

### State

* Preferred field name: `au:state`
* Acceptable field names: `state`
* Discouraged: `ste`

The contents MUST be the two or three-letter form of the state or territory ("VIC", "NT").

*KM: Case-sensitive?*

### Other administrative regions

These region types are also supported:

* `sa4`: "[Statistical area level 4](http://www.abs.gov.au/ausstats/abs@.nsf/0/B01A5912123E8D2BCA257801000C64F2)" (ABS)
* `sa3`: "[Statistical area level 3](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/E7369D1FCE596315CA257801000C64E5)" (ABS)
* `sa2`: "[Statistical area level 2](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/88F6A0EDEB8879C0CA257801000C64D9)" (ABS)
* `sa1`: "[Statistical area level 1](http://www.abs.gov.au/ausstats/abs@.nsf/0/7CAFD05E79EB6F81CA257801000C64CD)" (ABS) [not currently supported by Terria]
* `ced`: "[Commonwealth electoral division](http://www.abs.gov.au/ausstats/abs@.nsf/0/9C8331F55896F9C5CA2578D40012CF99?opendocument)" (ABS)
* `sed`: "[State electoral division](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/94496C7EA68A1522CA2578D40012CFB8)" (ABS)
* `ssc`: "[State suburbs](http://www.abs.gov.au/AUSSTATS/abs@.nsf/Previousproducts/2C6132C0B332C336CA2578D40012CF76)" (ABS)
* `cnt2`: "Two letter country codes" ([ISO 3166-1 Alpha 2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2))
* `cnt3`: "Three letter country codes" ([ISO 3166-1 Alpha 3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3))

*Which of these should be supported? http://www.abs.gov.au/websitedbs/D3310114.nsf/home/Australian+Statistical+Geography+Standard+(ASGS)*

*KM: Mesh blocks?*