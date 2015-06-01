#### initSearch()
Sets up Typeahead on input.

#### search()
Custom sorting function for Typeahead. Returns a object with 3 values:  
``` javascript
{ 'value' : xxx //string  
  'pointer' : 00 //2 or 3 digit integer  
  'year' : 0000 //4 digit integer  
}
```

#### noResults( query )
Returns a _"No Results"_ div for display to the user.

#### renderSuggestion( query )
Renders the suggestions for the query.

#### displayResults( suggestion )
Changes the `selectedPoint` on the map and moves the timeline to the appropriate year.