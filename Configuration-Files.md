All the editable configurations are located in the `csv` folder.

1. `chronology.csv` - List of historical events with text and year  
2. `fields.csv` - Fields on the server to pull data from and their English transliteration. Last column refers to whether or not to include that field in the list of tags. **NOTE:** At the moment, a maximum of 5 fields may be pulled from the server.  
3. `icons.csv` - List of formats with their associated FontAwesome icon  
4. `locations.csv` - List of known locations and their associated latitude and longitude.   
5. `reports.csv` - List of reports. `Documents` are a semi-colon separated list of timeline entries.   
6. `field_mapping.csv` - A one to one mapping configuration file to match the server names with names the application is expecting. E.g. For the missionaries project, the server has `datea` and the application is expecting `date`.