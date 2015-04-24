#### init()
Calls all the various initialization functions for the various parts of the app.

#### initEvents()
This function inits all the various events that the user can fire (e.g. mouse clicks on specific buttons). If there are a lot, delegate to a separate function contained in it's relevant area js file (e.g. `sidebarEvents()` is called from here but the actual function is located in the `sidebar.js` file).

#### loadData()
Using an AJAX call, calls the loadData.php script (in case the cache needs to be refreshed). Then reads the cache (`data.json`) file for use in the rest of the application.

PHP script supports the following variables:  
`fields` : array - array of fields see here for possible options  
`force` : boolean - if true, force a refresh of the cache  
`collection` : string - the collection that the PHP script will query - should be set to 'p15963coll18' for the Burma Missionaries project

#### resize()

#### showIntro()