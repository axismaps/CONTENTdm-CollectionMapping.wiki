## Overview

This script handles all the data loading and caching for CONTENTdm. The flow of the script is:

1. Check the age of the cache file.
2. If it is still valid, read it's contents and output them.
3. If it is invalid, load / process new data.

## Functions

#### checkCacheAge()
Reads the age of the cache file and return true if it is less than _1 week_ old.

#### loadData( fields )
Takes an array of field names and loads entries from the database. If there are more than 5 field names, run **getEntries()** multiple times and combine. Processes data into JSON format then sends JSON to output and saves as a new cache file.

## JSON Output
Array of entry objects
```json
{
  "tags" : [ "a", "b", "c", "d" ], // list of all tags used
  "formats" : [ "z", "y", "x" ], // list of all formats used
  "minYear" : 1111,
  "maxYear" : 9999,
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