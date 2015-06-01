#### lightboxEntry( $entry, data )
This function takes a timeline entry and its associated data and creates a lightbox with a pdf or image viewer and the entry's associated metadata.

#### lightboxReport( $report, data )
This function takes a report and its associated data and creates a lightbox with an image viewer and the report's associated metadata. A _"View Report"_ button is created so the user can then view all the timeline entry's associated with that report.

#### startLightbox( $content, data, callback )
Does a lot of the actual work in creating the Lightbox. Called by both the `lightboxEntry()` and `lightboxReport()` functions.

#### lightboxPDF( $div, pointer )
Loads up the pdf viewer with the actual pdf file linked. `Pointer` refers the id of the pdf file on the server.

#### onFullImageLoad( image, container )
Loads a full resolution image into the `container` referenced.