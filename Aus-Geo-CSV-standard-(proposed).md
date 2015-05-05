This is an open standard for publishing point or administrative region geospatial data in CSV format to data.gov.au. Datasets in this format can be displayed on National Map, but will be useful for other purposes too.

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

* Preferred field names: `lat`, `lon`
* Accepted field names: `latitude`/`longitude`; `lat`, `lng`

Each MUST be a number in decimal degrees (EPSG:4326). Numbers SHOULD NOT be enclosed in double quotes.

### Postcode

A four digit postcode.

* Preferred field name: `au:postcode`
* Acceptable field names: `postcode`

For greater precision, additional fields `suburb` and `state` MAY be provided. For example: `postcode` 3068, `suburb` Clifton Hill, `state` VIC.

### Local Government Area

* Preferred field name: `au:lga`
* Acceptable field names: `lga`

The contents MUST be the short form of the LGA name, with no "City of", "Council" etc. For example: "Melbourne", "Greater Geelong". It SHOULD be capitalised like this.

*Is there a standard ID that can be used?*

### State

* Preferred field name: `au:state`
* Acceptable field names: `state`

The contents MUST be the two or three-letter form of the state or territory ("VIC", "NT").

### Other administrative regions

*Which of these should be supported? http://www.abs.gov.au/websitedbs/D3310114.nsf/home/Australian+Statistical+Geography+Standard+(ASGS)*