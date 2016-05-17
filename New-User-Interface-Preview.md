The preview of NationalMap with the new user interface may be found here:
https://preview.nationalmap.nicta.com.au

Please keep in mind that this is a work in progress and _it will have bugs_.  Please report bugs by [filing issues on GitHub](https://github.com/NICTA/nationalmap/issues/new) or by clicking the `Give feedback` inside NationalMap.

## Known Problems

* The drag and drop file UI sometimes gets stuck. [#1435](https://github.com/TerriaJS/terriajs/issues/1435)
* When switching to full screen mode or between portrait and landscape view on a mobile device, Leaflet (2D) does not resize.
* Some information is missing from the catalog item info page (under the preview map). [#1457](https://github.com/TerriaJS/terriajs/issues/1457)
* Printing does not work well.
* Older versions of Internet Explorer (such as 9 and 10) are not well tested and are very likely to have significant bugs.
* Terrain height is continually polled on high DPI displays [#1523](https://github.com/TerriaJS/terriajs/issues/1523)
* Group loading indicator is not shown once the group contains some items [#1524](https://github.com/TerriaJS/terriajs/issues/1524)
* New UI doesn't use basemap-specified highlight color [#1528](https://github.com/TerriaJS/terriajs/issues/1528)
* The "About" button in the top-right doesn't work.
