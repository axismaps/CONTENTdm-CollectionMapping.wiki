Call this page to load any image from the server. It takes 3 URL variables.  
`id`: **Required** id/pointer of the image to be loaded  
`size`: Should be 'full' or 'small'. Defaults to 'full'.    

The script checks if the image already exists in `images/` and if not, grabs the file from the server, creates a temp file from it (based on the id so the temp file is unique), runs it through Imagick to get the two sizes of 'full' and 'small', and stores the resulting files in `images/`.

The script ends by redirecting to the jpg that is in `images/`.