#### drawTimeline()
Creates timeline elements for all available years. Adds click listener to expand and collapse entries.

#### expandEntry( entry )
Expands a single entry within a year

#### drawYear( year )
Creates a timeline element for a year, building an accordion list of individual entries for that year.

#### selectYear( year )
Moves timeline to specified year and 

#### advanceTimeline()
Move timeline to next year

#### rewindTimeline()
Move timeline to previous year

#### recenterTimeline()
Keeps active year in the center of the timeline area when window size changes.

#### loadTimelineImages( year )
For lazy loading of images in the timeline. This is called by things like `selectYear`. Sets image sources for the specified year and two years on either side. This way images are only loaded when a year is actually coming into view.

#### getSubjectLinks( subject )
A helper function to split semicolon-separated list of subjects into individual links.