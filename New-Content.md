Switching the app to a different content server requires several steps.

#### 1. Replace code with new information
**index.html**  
Line 6 - HTML header - the snippet of text that shows up in the tab  
Line 29 - title and subtitle

**js/init.js**   
Line 9 - collectionAlias should be set to the collection number of the server - e.g. for the missionaries project, this number is _p15963coll18_.  
Lines 12-15 - mapBounds - set the maximum mapBounds here. If the entire world is wanted, set these to
```
{
north: 90,
south: -90,
east: 180,
west: -180
}
```
Line 17 - maxZoom - the maximum allowed zoom  
Line 18 - minZoom - the minimum allowed zoom  
Line 19 - startCoords - a Lat/Long array of the starting location  
Line 20 - startZomo - the starting zoom level  
Lines 73-74 - the title and subtitle again  

**php/loadImage.php**  
Line 3 - Change the collectionAlias to the collection number of the server

#### 2. Remove tiles code

#### 3. Delete contents of php/cache folder
Delete the contents of the `php/cache` folder

#### 4. Update chronology.csv
Update/change the `csv/chronology.csv` file to reflect the new project

#### 5. Update fields.csv to match server
Get the list of potential fields by going to this the following web address, but changing COLLECTIONALIAS to the new collection number. [https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetCollectionFieldInfo/COLLECTIONALIAS/json](https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetCollectionFieldInfo/p15963coll18/json)

You will also need to update the `php/loadData.php` file as well. This can get complicated. All the php fields need to match the server fields exactly. 

#### 6. Delete contents of/update contents locations.csv
Delete the contents of `csv/locations.csv`.

#### 7. Write new reports for reports.csv
Delete the contents of `csv/reports.csv` and input any new ones for the new project.