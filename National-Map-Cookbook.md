This page describes how to do some things that commonly need doing when building an application on top of National Map.

# Add a data source to the initial catalog that is loaded at startup

The initial catalog is loaded at startup from [init_nm.json](https://github.com/NICTA/nationalmap/blob/master/public/init_nm.json).  The easiest thing to do is to find a similar data source in the list, and mirror yours after that.  You can also find the complete list of data item "types" in [registerGeoDataViewModels.js](https://github.com/NICTA/nationalmap/blob/refactor/src/ViewModels/registerGeoDataViewModels.js).  The list of properties that are supported by a given data source type can be found in the type's view-model class file (for example, [WebMapServiceDataSourceViewModel](https://github.com/NICTA/nationalmap/blob/refactor/src/ViewModels/WebMapServiceDataSourceViewModel.js)) in the `updateFromJson` function.

# Programmatically add a data source to the catalog

To programmatically add an item to the catalog, first, find the group you want to add it to:

    var catalog = ...; // catalog is an instance of GeoDataCatalogViewModel

