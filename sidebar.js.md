[Relevant design doc](https://www.dropbox.com/s/9yihprcxkgihwhc/navigation.png?dl=0)

#### sidebarEvents()
All the various navigation events for the sidebar

#### allDocs()
Sets everything back to the defaults by programmatically clicking on the various clear buttons.

#### initFilters()
Initializes the various parts of the Filters sidebar

#### initTags()
Initializes the various parts of the Tags sidebar

#### createTempTag( name )
Creates a temporary tag in the tag list for those that occur less than 5 times and so aren't displayed in the full tag list.

#### initSummary()
Shows the Summary sidebar

#### initAbout()
Initializes the event that opens the lightbox displaying the About section

#### getIcon( text )  
Matches `text` with an icon from `csv/icons.csv` to show next to it. Returns an html string. The default is specified in the CSV file.