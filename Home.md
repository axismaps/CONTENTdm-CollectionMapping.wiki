## Guiding Principles
1. Visually engaging presentation
2. Student involvement through reports
3. Easily re-deployable to other CONTENTdm instances

## Data Basics
Data is loaded directly from the CONTENTdm database using a PHP script that accesses the [API](http://www.contentdm.org/help6/custom/customize2a.asp) via cURL and caches the result in a JSON file for a set period of time. This should minimize the impact on their database and allow some server-side processing of data that is retrieved.

## Code Basics
Mapping will be done through a standard Leaflet implementation with the clustering plugin. All map points will link _both ways_ to corresponding entries in the timeline. To ensure the map is easily re-deployable, all database specific parameters (end-points, fields, etc) should be stored as vars outside of functions where they can be quickly modified.

Three global variables will be used to keep the namespace under control:  
`ServerVars` - All server side variables should be stored here (e.g. end-points, fields, etc...)  
`AppVars` - Application variables should be stored here (e.g. map, window.height, etc...)
`DataVars` - Actual data variables should be stored here  
Every variable that is needed outside of any one function should be stored under one of these two globals.