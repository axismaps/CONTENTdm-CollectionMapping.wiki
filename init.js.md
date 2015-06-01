#### main
Runs `loadData()` on document load. Sets up all the global variables (`ServerVars`, `AppVars`, and `DataVars`)

#### init()
Calls all the various initialization functions for the various parts of the app.  

#### initEvents()
This function inits all the various events that the user can fire (e.g. mouse clicks on specific buttons). If there are a lot, delegate to a separate function contained in it's relevant area js file (e.g. `sidebarEvents()` is called from here but the actual function is located in the `sidebar.js` file).

#### resize()
This function is called on window resize and resets the timeline height as well as calling two functions that need to be redone whenever the timeline height changes.

#### update()
Any piece of the app that needs updating after the filter function is run (or any other function is run) is called here.

#### loadData()
Using an AJAX call, calls a sequence of configuration files (`csv/icons.csv`, `csv/reports.csv`, and `csv/chronology.csv`), parses them using [PapaParse](http://papaparse.com/), and then calls the `php/loadData.php` script (in cases where the cache needs to be refreshed). Finally, it parses the cache (`data.json`) file returned by `loadData.php` for use in the rest of the application.

PHP script supports the following variables:  
`fields` : array - array of fields see here for possible options  
`force` : boolean - if true, force a refresh of the cache  
`collection` : string - the collection that the PHP script will query - should be set to 'p15963coll18' for the Burma Missionaries project

#### `getAcrobatInfo = function()`
This function determines whether the user can view pdf files in their browser (some tablet users can't) and returns information about the browser, whether acrobat is installed, and the version if it is.