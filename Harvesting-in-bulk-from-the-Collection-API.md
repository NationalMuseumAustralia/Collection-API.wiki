The Collection API allows users to "harvest" data in bulk, by making repeated queries. 

The API also provides a feature to allow users to efficiently maintain a local cache of the data that interest them over time, without having to harvest all that data again and again, by retrieving only changes to the data.

## Querying

To harvest records, you must specify some search criteria. If you wish to harvest _all_ records, you should use the `text` query parameter with a value of "`*`"; this will return any record which contains any text at all (i.e. all records). e.g. to harvest all objects, use the URL:

`/object?text=*`

Different base URLs can be used to harvest not just `object` records, but also `place`, `party`, `collection` and `narrative` records. e.g. to harvest all place records, use the URL:

`/place?text=*`

## Pagination

For performance reasons, the API does not always immediately return all the records which match a query. Instead, the matching records are divided into "pages" containing a certain number of records, and the initial query returns only the first such page of matching records. To retrieve the second and subsequent pages, it's necessary to make more API calls. 

### Page size

By default, the number of records returned in a single page is 50, but it can be increased (up to a maximum of 100) by using the `limit` parameter. e.g.

`/object?text=*&limit=100`

For a harvester, it usually makes sense to increase the page size to the maximum.

### Retrieving subsequent pages

To retrieve a sequence of pages, you would first issue an API request for the records which you wish to harvest, e.g.

https://data.nma.gov.au/object?text=bark

The result would be a JSON document in one of the two data formats which the API offers; a "simple" JSON conforming to the JSON-API specification, or a "Linked Data" JSON-LD format. The preferred way to specify a format is to send an  HTTP `Accept` header of either `application/vnd.api+json` or `application/json`, for the "simple" JSON format, or `application/ld+json` for the JSON-LD format. Alternatively, a `format` parameter can be appended to the query URL, with the value `simple` or `json-ld`.

When the "simple" JSON format is used, the response will contain a `data` array containing the actual records (the contents of the array are replaced below with "`...`", for clarity). If there are more pages of data, the response will include a "links" object containing a "next" string whose value is a relative URL to request the next page of data.

This query URL asks for all objects which contain the word `bark`:

`https://data.nma.gov.au/object?text=bark`

The JSON-LD response to this query would be:

```json
{
  "data": [ ... ],
  "meta": {
    "results": 2410
  },
  "links": {
    "next": "object?text=bark&offset=50"
  }
}
```

To retrieve the second page, you would issue an HTTP request using the `next` URL:

https://data.nma.gov.au/object?text=bark&offset=50

To complete the harvest, repeat this process until you receive an API response which does not include a `next` link:

https://data.nma.gov.au/object?text=bark&offset=2400

```json
{
  "context": "/context.json",
  "id": "object?text=bark",
  "type": "Aggregation",
  "entities": 2410,
  "aggregates": [ ... ]
}
```

If using the JSON-LD format, the response will contain an `aggregates` array containing the actual records (the contents of the array are replaced below with "`...`", for clarity). If there are more pages of data, the response will include a "next" string whose value is a relative URL to request the next page of data.

This query URL asks for all objects which contain the word `bark`:

`https://data.nma.gov.au/object?text=bark`

The JSON-LD response to this query would be:

```json
{
  "context": "/context.json",
  "id": "object?text=bark",
  "type": "Aggregation",
  "next": "object?text=bark&offset=2350",
  "entities": 2410,
  "aggregates": [ ... ]
}
```

To retrieve the second page, you would issue an HTTP request using the `next` URL:

https://data.nma.gov.au/object?text=bark&offset=50

To complete the harvest, repeat this process until you receive an API response which does not include a `next` link:

https://data.nma.gov.au/object?text=bark&offset=2400

```json
{
  "context": "/context.json",
  "id": "object?text=bark",
  "type": "Aggregation",
  "entities": 2410,
  "aggregates": { ... }
}
```

## Incremental harvesting

The `datestamp` field records the date on which the API record last changed. NB this is different to the modified field, which records the date at which a specific internal database record was changed. A record in the API may have a number of data sources, and it will be updated when any of those source records change. For instance an object record in the API may change when the internal object record has changed, or when one of the images of the object has changed, or when one of the people related to the object has changed. Generally harvester applications using the API to maintain an cache of the data should use the datestamp field to request data. To request data which changed on a specific day, specify the day as the value of the datestamp parameter, like so datestamp=2018-08-13, or to retrieve data which had changed between a pair of dates, the harvester can format the two dates by inserting +TO+ between them, and enclosing the pair in square brackets, e.g. to retrieve data which was updated from the 13th of August 2018 until the year 2999, a harvester could use this query: datestamp=[2018-08-13%20TO%202999]

### deleted records

TODO