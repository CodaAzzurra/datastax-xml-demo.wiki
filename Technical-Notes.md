# Application Overview

## Schema Setup and Teardown
Coming soon...

## Bulk Load
When launched, `BulkDataLoader` will loop through the `sample_data/xml-movies` directory and attempt to process all non-hidden files that have the `.xml` extension. First `BulkDataLoader` uses `XmlMovieFileParser`, which will read the XML file to a byte array, build a `org.w3c.dom.Document` representing the movie XML, and finally parse that into a `Movie` object. Assuming all has gone well so far, `BulkDataLoader` will now use `MovieDao` to insert the data from the `Movie` object into the DSE cluster.

## Web Server
Coming soon...

# Technical Questions

## Why do we store the XML source data as a blob (and not as text)?
This choice was somewhat arbitrary. Both `blob` and `text` would work fine in this case.

More coming soon...