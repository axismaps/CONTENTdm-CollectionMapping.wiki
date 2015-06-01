#### filter( type )
The filter function grabs `DataVars.data` and filters it based on the parameters in `DataVars.filters`. It overwrites the result to `DataVars.filteredData`. It takes one parameter which specifies whether the data should be sorted by `alpha` or `date`. If nothing is specified, it defaults to `alpha`. It also sets `DataVars.filteredData.minYear` and `DataVars.filteredData.maxYear` based on the new data set.  

#### sortByDate()
Takes `DataVars.filteredData` and sorts it by `entries.date.year`