#### drawTimeline()
Creates timeline elements for all available years. Adds click listener to expand and collapse entries.

#### expandEntry( $entry )
Expands a single entry within a year

#### drawYear( year )
Creates a timeline element for a year, building an accordion list of individual entries for that year.

#### selectYear( year, noAutoScroll, noImages )
Moves timeline to specified year. Hides all years except the specified one and 2 entries in either direction.  
`noAutoScroll == true` will not recenter the timeline on the specified year.  
`noImages == true` will not load any images

#### advanceTimeline()
Move timeline to next year

#### rewindTimeline()
Move timeline to previous year

#### recenterTimeline()
Keeps active year in the center of the timeline area when window size changes.

#### timelineScroll()
Automated scrolling to center the timeline on the middle of the year in the middle of the screen (as opposed to the leaving it potentially half-way between two years).  

#### timelineScrollStop()
Stops any scrolling and recenters the timeline on the current visible year.

#### loadTimelineImages( year )
For lazy loading of images in the timeline. This is called by things like `selectYear`. Sets image sources for the specified year and two years on either side. This way images are only loaded when a year is actually coming into view.

#### getTagLinks( tag )
A helper function to split semicolon-separated list of subjects into individual links.

#### drawChronology()
Draws any special chronology events that are stored in `csv/chronology.csv` (e.g. WWII events). The design makes a distinction between years where only one special event is shown and years where multiple events are shown (these are collapsed into a single div).