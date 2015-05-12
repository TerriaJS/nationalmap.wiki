**Aus Geo CSV** is a convention for publishing **point** or **region-mapped** geospatial data in CSV format to data.gov.au and other data.<state>.gov.au sites. Datasets in this format are supported by Terria (and hence the [National Map](http://nationalmap.gov.au/)) and will be useful for other purposes too. A `state` column in a CSV file tagged `aus-geo-csv` can unambiguously be understood to refer to an Australian state, for example.

Datasets with line feature or explicit polygons (instead of references to standard polygon boundaries) are not covered by this standard, and should be provided as GeoJSON.

In this document:

* "Recommended": The best field name for maximum reusability. Supported by Terria (the software that runs the National Map).
* "Accepted": A field name which is reasonably reusable. Generally supported by Terria.
* "Discouraged": A field name which is ambiguous or not intuitive to a wide audience, but may be commonly used due to existing software. Possibly supported by Terria but may be discontinued.
* "Avoid": A field name or format which harms reusability and should be avoided. It will not be supported by Terria.

It is generally acceptable to include "discouraged" or "avoid" fields if there is also recommended or accepted fields as the recommended or accepted fields will be used.

**Status: work in progress, comments welcome.**

## General recommendations

Geospatial fields SHOULD be provided after all other fields.

The CSV format MUST:

* Use `,` as field delimiter
* Use `\r\n` (Windows) or `\n` (Linux, OSX) as end of line character
* Use double quotes around any value containing a comma, and double-double quotes to represent double quotes: `"like ""this"""`

It SHOULD be encoded in UTF-8. Headers are not considered to be case-sensitive.

Consider publishing the data as a [Tabular Data Package](http://dataprotocols.org/tabular-data-package/) by following those recommendations and including a `datapackage.json`.

## Tags
In data.gov.au, datasets that conform to this standard SHOULD be tagged "`aus-geo-csv`". The dataset MUST NOT contain CSV files that do not conform (but may contain other non-CSV files) as these may be ambiguous and lead to confusing display in the National Map and other services.

## Fields

###Quick summary
Tables should look like one of these:

```
ID,Population,LGA_name,State
1,100600,Melbourne,VIC
```
or

```
ID,Population,Postcode,State
1,28000,3000,VIC
```

or

```
ID,Name,Lat,Lon
1,Bacchus Marsh Airport,-37.7313,144.4212
```
EITHER a latitude/longitude pair, OR one or more of the following region fields should be provided.

### Latitude/longitude

* Recommended field names: `lat`, `lon` [the only format currently supported by Terria]
* Accepted field names: `latitude`, `longitude`; `lat`, `lng` [Terria support imminent]
* Discouraged: `x`, `y`; 
* Avoid: `WKT` (single column with data in `POINT(-37.8 144.9)` format); `easting`, `northing`; GeoJSON

Each MUST be a number in decimal degrees. Numbers SHOULD NOT be enclosed in double quotes.

Locations SHOULD be given in the GDA94 datum ([EPSG:4283](http://spatialreference.org/ref/epsg/4283/)), but WGS84 is acceptable ([EPSG:4326](http://spatialreference.org/ref/epsg/4326/)). The difference is [generally less than one metre](http://www.geoproject.com.au/gda.faq.html). The datum chosen SHOULD be indicated in the metadata for the dataset.

### Postcode

A four digit postcode.

* Recommended field name: `postcode` [supported by Terria, currently displayed using POA boundaries]
* Acceptable (if referring to ABS "postal area"): `poa` [supported by Terria]

For greater precision, additional fields `suburb` and `state` MAY be provided. For example: `postcode` 3068, `suburb` Clifton Hill, `state` VIC.

(Note a POA "postal area" is [not quite the same as a postcode](http://www.abs.gov.au/websitedbs/censushome.nsf/home/factsheetspoa?opendocument&navpos=450).) 

### Local Government Area
#### By ID
* Recommended field name: `lga_code` [Terria support imminent]
* Acceptable field name: `lga` [currently supported by Terria]

This MUST be the 5 digit code [described by the ABS](http://www.abs.gov.au/AUSSTATS/abs@.nsf/DetailsPage/1270.0.55.003July%202011). For example, Brisbane is 31000. Complete lists are available [here](http://www.abs.gov.au/AUSSTATS/abs@.nsf/DetailsPage/1270.0.55.003July%202011).

#### By name
This field SHOULD be used as a human-readable addition to `lga_code` or as an alternative if combined with a 'state' column. It SHOULD NOT be used alone. This field is not currently supported by Terria.

* Recommended field name: `lga_shortname` [not currently supported by Terria]
* Acceptable field names: `adm2` [not currently supported by Terria]

The contents MUST be the short form of the LGA name, with no "City of", "Council" etc. For example: "Melbourne", "Greater Geelong". It SHOULD be capitalised like this. 

A separate `state` column (and/or 'lga_code' column) MUST be provided, as LGA names are not unique across states.

### State

* Recommended field names: `state` [supported by Terria]
* Discouraged: `ste` [supported by Terria]

The contents MUST be the two or three-letter form of the state or territory ("VIC", "NT"). It is not considered to be case-sensitive.

### ABS statistical regions

These statistical area types [defined by the ABS](http://www.abs.gov.au/websitedbs/d3310114.nsf/home/australian+statistical+geography+standard+%28asgs%29) are all currently supported by Terria unless stated otherwise:

* `sa4`: "[Statistical area level 4](http://www.abs.gov.au/ausstats/abs@.nsf/0/B01A5912123E8D2BCA257801000C64F2)" (ABS)
* `sa3`: "[Statistical area level 3](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/E7369D1FCE596315CA257801000C64E5)" (ABS)
* `sa2`: "[Statistical area level 2](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/88F6A0EDEB8879C0CA257801000C64D9)" (ABS)
* `sa1`: "[Statistical area level 1](http://www.abs.gov.au/ausstats/abs@.nsf/0/7CAFD05E79EB6F81CA257801000C64CD)" (ABS) [not currently supported by Terria for performance reasons]
* `ced`: "[Commonwealth electoral division](http://www.abs.gov.au/ausstats/abs@.nsf/0/9C8331F55896F9C5CA2578D40012CF99?opendocument)" (ABS)
* `sed`: "[State electoral division](http://www.abs.gov.au/ausstats/abs@.nsf/Latestproducts/94496C7EA68A1522CA2578D40012CFB8)" (ABS)
* `ssc` (`suburb` acceptable, currently treated as a synonym): "[State suburbs](http://www.abs.gov.au/AUSSTATS/abs@.nsf/Previousproducts/2C6132C0B332C336CA2578D40012CF76)" (ABS)

### Other boundaries

* `cnt2` (`iso2` acceptable): "Two letter country codes" ([ISO 3166-1 Alpha 2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2))
* `cnt3` (`iso3` acceptable): "Three letter country codes" ([ISO 3166-1 Alpha 3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3))