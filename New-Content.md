Switching the app to a different content server requires several steps.

#### 1. Replace code with new information
**index.html**  
Line 6 - HTML header - the snippet of text that shows up in the tab  
Line 29 - title and subtitle

**js/init.js**   
Line 9 - `collectionAlias` should be set to the collection number of the server - e.g. for the missionaries project, this number is _p15963coll18_.  
Line 10 - `useTiles` - true/false - whether the project is using the historic tiles located in the `tiles/` folder.  
Lines 13-16 - `mapBounds` - set the maximum mapBounds here. If the entire world is wanted, set these to
```
{
  north: 90,
  south: -90,
  east: 180,
  west: -180
}
```
Line 18 - `maxZoom` - the maximum allowed zoom  
Line 19 - `minZoom` - the minimum allowed zoom  
Line 20 - `startCoords` - a Lat/Long array of the starting location  
Line 21 - `startZoom` - the starting zoom level  

**php/loadImage.php**  
Line 3 - Change the `collectionAlias` to the collection number of the server

#### 2. Remove tiles folder (optional)
If the new project is not using tiles, delete the folder as it isn't needed. Make sure to set `useTiles` in the `init.js` file to `false` (covered above).

#### 3. Delete contents of php/cache folder
Delete the contents of the `php/cache` folder

#### 4. Update Chronology
Update/change the `csv/chronology.csv` file to reflect the new project. The first line should read `start,end,text`.

#### 5. Update Fields
Get the list of potential fields by going to the following web address, but changing COLLECTIONALIAS to the new collection number. [https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetCollectionFieldInfo/COLLECTIONALIAS/json](https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetCollectionFieldInfo/p15963coll18/json)

Update `csv/fields.csv` with all the needed fields. The first column is the name as shown on the ContentDM server. The second column is a human readable version. The third column is true if the field is to be included with the tags list, false if not.  

Update `csv/field_maps.csv` with the field mapping from the ContentDM server with the application. **Only** the second column should be modified. The second column should match what the ContentDM server provides.  
For example, in the Herbarium project, the date information is stored in the ContentDM server as `datea`. So the date line should read:  
`date,datea`  

#### 6. Delete stored Locations
Delete the contents of `csv/locations.csv`. Leave the first line as `name,lat,lng`.

#### 7. Write new reports
Delete the contents of `csv/reports.csv` and input any new ones for the new project. Leave the first line as `Title,Description,Author,CoverImage,Documents`.

#### 8. Change icons
Update the icons in `csv/icons.csv` with appropriate icons from [Font Awesome](http://fontawesome.io/icons/). The first column should match the category name.