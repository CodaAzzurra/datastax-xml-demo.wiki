# Application Overview

## Schema Setup and Teardown
Coming soon...

## Bulk Load
When launched, `BulkDataLoader` will loop through the `sample_data/xml-movies` directory and attempt to process all non-hidden files that have the `.xml` extension. First `BulkDataLoader` uses `XmlMovieFileParser`, which will read the XML file to a byte array, build a `org.w3c.dom.Document` representing the movie XML, and finally parse that into a `Movie` object. Assuming all has gone well so far, `BulkDataLoader` will now use `MovieDao` to insert the data from the `Movie` object into the DSE cluster.

## Web Server
Coming soon...

# Technical Questions

## Why do we store the XML source data in a Cassandra cell (and not in an object store such S3)?
In this case, the movie XML files are all small, with none larger than 4KB. This is well within the technical limits of Cassandra and also well within our recommended best practices. Therefore storing the data directly in Cassandra is the simplest solution.

Were the XML files to grow significantly larger, say to greater than 10MB, then we should consider changing the model. In this new case, we might replace the `source_bytes` column with a `file_location` column containing a link to the source data on S3 (or the local file system, or a SAN).

A single column value may not be larger than 2GB. This is a technical limitation of Cassandra at time of writing. In practice we recommend that single column values are less than 10MB. Jorge Bay Gondra, a software engineer at DataStax, explains more precisely on [Stack Overflow]( http://stackoverflow.com/a/28898762).

## Why do we store the XML source data in Cassandra as a blob (and not as text)?
This choice was somewhat arbitrary. Both `blob` and `text` would work fine in this case.

## Why do we extract values from the XML and add them as Cassandra columns (rather than index the XML data directly)?
The short answer is efficiency. DSE Search is perfectly capable of indexing large documents, including large XML documents. However if we know the specific fields on which we want to search, it is far more efficient to index individual Cassandra columns rather than an entire XML document.

More coming soon...