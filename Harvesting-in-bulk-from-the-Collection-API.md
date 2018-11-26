The Collection API allows users to "harvest" data in bulk, by making repeated queries. 

The API also provides a feature to allow users to efficiently maintain a local cache of the data that interest them over time, without having to harvest all that data again and again, by retrieving only changes to the data.

## Pagination

TODO

## Incremental harvesting

The `datestamp` field records the date on which the API record last changed. NB this is different to the modified field, which records the date at which a specific internal database record was changed. A record in the API may have a number of data sources, and it will be updated when any of those source records change. For instance an object record in the API may change when the internal object record has changed, or when one of the images of the object has changed, or when one of the people related to the object has changed. Generally harvester applications using the API to maintain an cache of the data should use the datestamp field to request data. To request data which changed on a specific day, specify the day as the value of the datestamp parameter, like so datestamp=2018-08-13, or to retrieve data which had changed between a pair of dates, the harvester can format the two dates by inserting +TO+ between them, and enclosing the pair in square brackets, e.g. to retrieve data which was updated from the 13th of August 2018 until the year 2999, a harvester could use this query: datestamp=[2018-08-13%20TO%202999]

### deleted records

TODO