> Full API documentation is available at: http://www.contentdm.org/help6/custom/customize2a.asp

## Configuration
* **URL Endpoint:** https://server15963.contentdm.oclc.org
* **Project Alias:** p15963coll18

## Fields
All the fields in the collection can be seen by visiting: https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetCollectionFieldInfo/p15963coll18/json

Here's an example of all the fields for a single entry:  
https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmGetItemInfo/p15963coll18/105/json

The `loadData.php` loads all the lines in the `php/fields.csv` file and uses each line as the field for the Database query. The second part of each line is the Human Readable version and is used to populate header names throughout the rest of the app.  

## Loading Entries
All entries can be loaded using the query function like: https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmQuery/p15963coll18/0/title!subjec/title/1024/1/0/0/0/0/0/0/json

The first **0** loads all entries. The **title!subjec** section is a **!** separated list of column names (with a maximum of 5). The query will return a maximum of 1024 entires.

https://server15963.contentdm.oclc.org/dmwebservices/index.php?q=dmQuery/p15963coll18/0/title!subjec!Date!covera/title/1024/1/0/0/0/0/0/0/json

This one loads in date and location as well.

## Getting Images
http://cdm15963.contentdm.oclc.org/utils/ajaxhelper/?CISOROOT=p15963coll18&CISOPTR=10&action=2&DMSCALE=25

This loads a picture at scale of 25%.