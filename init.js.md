#### init()

#### initEvents()
This function inits all the various events that the user can fire (e.g. mouse clicks on specific buttons).

#### loadData()
Using an AJAX call, calls the loadData.php script (in case the cache needs to be refreshed). Then reads the cache (`data.json`) file for use in the rest of the application.

PHP script supports the following variables:  
`fields` : array - array of fields see here for possible options  
`force` : boolean - if true, force a refresh of the cache  
`collection` : string - the collection that the PHP script will query - should be set to 'p15963coll18' for the Burma Missionaries project

#### resize()

#### showIntro()