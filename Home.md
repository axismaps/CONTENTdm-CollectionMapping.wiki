## Guiding Principles
1. Visually engaging presentation
2. Student involvement through reports
3. Easily re-deployable to other CONTENTdm instances

## Various Docs and Links about the project
[Notes - denison_notes.rtf](https://axismaps.slack.com/files/ben/F044D1TTL/denison_notes.rtf)  
[Design Final - axismaps.github.io/denison/final/#1](http://axismaps.github.io/denison/final/#1)  
[Navigation Design - dropbox](https://www.dropbox.com/s/9yihprcxkgihwhc/navigation.png?dl=0)

## Data Basics
Data is loaded directly from the CONTENTdm database using a PHP script that accesses the [API](http://www.contentdm.org/help6/custom/customize2a.asp) via cURL and caches the result in a JSON file for a set period of time. This should minimize the impact on their database and allow some server-side processing of data that is retrieved.

## Code Basics
Mapping will be done through a standard Leaflet implementation with the clustering plugin. All map points will link _both ways_ to corresponding entries in the timeline. To ensure the map is easily re-deployable, all database specific parameters (end-points, fields, etc) should be stored as vars outside of functions where they can be quickly modified.

Three global variables will be used to keep the namespace under control:  
`ServerVars` _- All server side variables should be stored here (e.g. end-points, fields, etc...)_  
`AppVars` _- Application variables should be stored here (e.g. map, window.height, etc...)_
`DataVars` _- Actual data variables should be stored here_  
Every variable that is needed outside of any one function should be stored under one of these three globals (e.g. an `index` variable for a `map` function doesn't need to go in a global)

## Design Basics
NAVIGATION  
In the navigation scheme, there are two main controls for changing the map and timeline: All Docs and Reports. The map and timeline are always showing either All Documents or a single Report. The active red background color indicates what is being shown.

Depending on what is being shown, there are several secondary options that appear below the divider. All Docs can be filtered using Filters and Tags. Within Filters and Tags the relationship is OR. Between it is AND. The number of active filters and tags is displayed as a count. Reports cannot be filtered, but there is a “Summary” option to view the report introduction in a lightbox. A white icon and text indicate when mousing over the secondary options as well as when they are active.

At the very bottom is an “About” option that opens up a lightbox with information about the project as a whole.
