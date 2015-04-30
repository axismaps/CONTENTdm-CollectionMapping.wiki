## Overview

This script handles all the data loading and caching for CONTENTdm. The flow of the script is:

1. Check the age of the cache file.
2. If it is still valid, read it's contents and output them.
3. If it is invalid, load / process new data.

## Functions

#### checkCacheAge()
Reads the age of the cache file and return `false` if it doesn't exist or is less than _1 week_ old.

#### loadData()
Gets array of field names from the `$_REQUEST` object and loads entries from the database via cURL. If there are more than 5 field names, run cURL multiple times and combine. Writes server response to a `temp.json` file.

#### processData()
Reads the `temp.json` file. Processes it into usable form including compiling metadata (see below) and writes it to `data.json`. Also deletes the `temp.json` file when finished.

Metadata:  
1. List of possible tags that appear in at least 5 entries  
2. List of possible formats that appear in at least 5 entries  
3. Min / max year  

## JSON Output
Array of entry objects
```json
{
  "tags" : [ "a", "b", "c", "d" ],
  "formats" : [ "z", "y", "x" ],
  "minYear" : 1111,
  "maxYear" : 9999,
  "headers" : [
    {
      "subjec" : "Subject",
      "covera" : "Location",
      ...
    }
  ],
  "entries" : [
    {
      "title" : "...",
      "description" : "...",
      "year" : 9999,
      "tags" : [ "a", "b", "c" ],
      "format" : "...",
      "url" : "http://...",
      "location" : "..."
    },
    {
      ...
    }
  ]
}
```