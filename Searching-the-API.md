On this page:
* [Basic query](#basic)
    * [Basic query syntax](#syntax)
* [Common search strategies](#common)
    * [Objects with media/images](#media)
    * [Works by an artist](#artist)
* [Searchable fields](#fields)
    * [Date fields](#date-fields)
    * [Measurements](#measurements)
    * [Reverse-searchable fields](#reverse)

See also:
* [Getting started](Getting-started)
* [Retrieving objects by date, place, or party](Retrieving-objects-by-date,-place,-or-party)
* [Harvesting in bulk from the Collection API](Harvesting-in-bulk-from-the-Collection-API)

<a id="basic"></a>
# Basic query
For basic searching, specify your query terms in the `text` query string parameter.

```json
GET http://data.nma.gov.au/object?text=bark

[
  {
    "id": "21218",
    "type": "object",
    "additionalType": "Bark paintings",
    "title": "Bark painting",
    "collection": "Dr Howard Morphy collection no. 3",
    "identifier": "1985.0269.0015",
    ...
  },
  {
    "id": "18390",
    "type": "object",
    "additionalType": "Bark paintings",
    "title": "Bark painting",
    "collection": "Dr Helen M Wurm collection no. 2",
    "identifier": "1985.0112.0005",
    ...
  }
]
```

<a id="syntax"></a>
## Basic query syntax

| Query type | Example |
| --- | --- |
| Keyword | `?text=bark`
| Phrase | `?text="bark painting"`
| All words (and) | `?text=bark painting`
| Any words (or) | `?text=bark&text=wood`
| Wildcards | `?text=paint*`
| | `?modified=2018-04-*`
| Field search | `?title=bark&collection="Ruth Oldfield"`

<a id="common"></a>
# Common search strategies

<a id="media"></a>
## Objects with media/images
The media details appear in the `hasVersion` field, but you search in the `media` field (which contains the media's identifier).  

The returned `hasVersion` field contains one or more files, and each file contains one or more  `hasVersion` child records linking to each version of the file (e.g. thumbnail, preview).

Find every record in the object endpoint that has any media (i.e. has an identifier in the media field).

```json
GET http://data.nma.gov.au/object?media=*

[
  {
    "id": "124027",
    "type": "object",
    "title": "Oak oil stone",
    "hasVersion": [
      {
        "id": "MA67849706",
        "type": "StillImage",
        "identifier": "http://data.nma.gov.au/media/MA67849706#",
        "rights": "https://creativecommons.org/licenses/by-sa/4.0/",
        "rightsTitle": "CC BY-SA 4.0",
        "hasVersion":
        [
          {
            "type": "StillImage",
            "version": "preview image",
            "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivW/DAMS_INGEST/JOBS/WM_67828117/nma-acc-20183042-132-wm.jpg"
          },
          {
            "type": "StillImage",
            "version": "thumbnail image",
            "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivT/DAMS_INGEST/JOBS/WM_67828117/nma-acc-20183042-132-wm.jpg"
          },
          {
            "type": "StillImage",
            "version": "large image",
            "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderiv3/WM_67828117/nma-acc-20183042-132-wm_o3.jpg"
          }
        ]
      }
    ],
    ...
  },
  ...
]
```

Find object records containing the word ‘stone’ that also contain a media identifier.
```json
GET http://data.nma.gov.au/object?text=stone&media=*
```

<a id="artist"></a>
## Works by an artist
Find every record in the object endpoint with _both_ the words `sidney` and `nolan` in the `creator` field. Note that the `+` (plus sign) represents a space.

```json
GET http://data.nma.gov.au/object?creator=sidney+nolan
```

Find every record in the object endpoint with the party record `81731` in  the `creator_id` field.

```json
GET http://data.nma.gov.au/object?creator_id=81731
```

<a id="fields"></a>
# Searchable fields

| Endpoint | Field | Searches over... |
| --- | --- | --- |
| `/object` | `text` | All textual content
|           | `title` | Collection item labels
|           | `description` | All descriptions, incl. physical and significance (see below)
|           | `additionalType` | Collection item types, e.g. `rug`, `toy`
|           | `creator` | Names of people or organisations who helped produce collection items, incl. their role, e.g. `Designer`
|           | `contributor` | Associated people or organisations, incl. their relationship, e.g. `Collector`
|           | `temporal` | Dates associated with collection items, along with a textual label for the association, e.g. `Date of race`, [`1768 1771 voyage`](https://data.nma.gov.au/object?temporal=1768+1771+voyage)
|           | `spatial` | Places associated with collection items, incl. their relationship, e.g. `Place of race`
|           | `collection` | Collection names, e.g. `Winifred Hilliard collection no. 3`
|           | `collection_id` | Collection identifier, e.g. `5244`
|           | `acknowledgement` | e.g. `Donated through the Australian Government's Cultural Gifts Program by Wayne and Vicki McGeoch`
|           | `location` | Location where the object is displayed in the Museum e.g. `Landmarks: People and Places across Australia gallery`; use `location=*` to find all objects which are currently on display.
|           | `source` | Objects which are on loan from another institution will contain `Inward loan`; otherwise this field is blank.
|           | `medium` | Materials collection items are made of, e.g. `wood`
|           | `unitText` | The unit of measurement of the object's dimensions, e.g. `mm`, `cm`
|           | `unitTextWeight` | The unit of measurement of the object's weight, e.g. `g`, `kg`
|           | `rights` | Rights or licences for re-use of images/media e.g. `CC BY-NC-SA 4.0`
|           | `identifier` | Accession numbers, e.g. `1984.0010.0721`
|           | `seeAlso` | URL of a web page which objects are known to be related to. NB you will need to URL-encode the page URL to use it as the value of the `seeAlso` parameter, e.g. [http://www.nma.gov.au/​exhibitions/​expedition_photographs_h_basedow_1903_1928/](https://data.nma.gov.au/object?seeAlso=http%3A%2F%2Fwww.nma.gov.au%2Fexhibitions%2Fexpedition_photographs_h_basedow_1903_1928%2F)
|           | `media` | IRIs of attached media (search `*` to discover items with media attached)
|           | `modified` | Dates when records were last modified in the museum catalogue
|           | `issued` | Dates when records were released on to the Museum's Collection Explorer website
|           | `contentDescription` | Descriptions of collection items
|           | `physicalDescription` | Physical descriptions of collection items
|           | `educationalSignificance` | Contextual descriptions explaining why collection items were collected
|           | `significanceStatement` | Statements on the significance of collections and the items in them
|           | `status_code` | HTTP status code of record; search for `410` to retrieve a list of deleted records
| `/narrative`  | `text` | All textual content
|               | `title` | Narrative labels
|               | `description` | Narrative text
|               | `modified` | Dates that records were last modified in the museum catalogue
|               | `status_code` | HTTP status code of record; search for `410` to retrieve a list of deleted records
| `/party`  | `text` | All textual content
|           | `name` | Names of people or organisations
|           | `gender` | Person's gender
| `/place`  | `text` | All textual content
|           | `title` | Names of locations, e.g. `Victoria, Australia`
|           | `geo` | Geo coordinates, e.g. `-12.2528,136.892`

<a id="date-fields"></a>
## Date fields

In addition to the free text fields listed above, there are some fields which can be searched _as dates_, including by specifying a date range.

Date search fields can be specified in the form `YYYY-MM-DD`. Valid queries can specify just the year, or just the year and month, or a year, month and day. e.g.

* `datestamp=2018-08-13`
* `temporal_date=1950`

Date search fields can also be specified as _ranges_. To retrieve resources belonging to a range of dates, format the start and end dates by inserting `+TO+` (or equivalently `%20TO%20`; NB both `+` and `%20` are used in a URL to represent a space) between them, and enclosing the pair in square brackets, e.g. to retrieve records updated from the 13th of August 2018 until the year 2999, use this query: `datestamp=[2018-08-13%20TO%202999]`

| Endpoint  | Field | Meaning |
| --- | --- | --- |
| (all)     | `datestamp` | Date on which the API resource last changed. Generally "harvester" applications using the API to maintain a cache of API data should use the `datestamp` field to request updates. See [Harvesting in bulk from the Collection API](Harvesting-in-bulk-from-the-Collection-API) for more about using this field|
|                   | `issued_date` | The date of first publication of the information resource in the web API
|                   | `modified_date` | The date at which the web API resource's _primary_ data source was last updated.
| `/object` | `temporal_date` | The date of an event in the life of an object; it may be the date the object was created, or acquired, or exhibited, or any other kind of date.

<a id="measurements"></a>
## Measurements

The following fields are used to query for objects with particular measurements. Numeric fields can be searched either for an exact value, or more usefully, for a matching _range_. Ranges are specified by giving a low and a high value separated by `+TO+`, and surrounded by square brackets. For example, to search for objects exactly 5mm high, use the query `/object?height=5&unitText=mm`. To search for objects whose height is in the range 5 to 10mm, use the query `/object?height=[5+TO+10]&unitText=mm`

| Endpoint  | Field | Meaning |
| --- | --- | --- |
| `/object` | `unitText` | The measurement unit for width, height, length, depth, typically `mm`
|                   | `width` | The width of the object
|                   | `height` | The height of the object
|                   | `length` | The length of the object
|                   | `depth` | The depth of the object
|                   | `unitTextWeight` | The measurement unit for weight, typically `g`, but also `kg`, `lb`, `oz` and `tonne`
|                   | `weight` | The weight of the object

Dimensions can be combined, as in this search for very small dogs (items called `dog` which are small enough to fit inside a 100mm cube):
<https://data.nma.gov.au/object?title=dog&length=[0+TO+100]&width=[0+TO+100]&height=[0+TO+100]&unitText=mm>

<a id="reverse"></a>
## Reverse-searchable fields

These fields only search over record IDs to discover known-related records. For example, if you have a person's party ID `12473`, you can search for that ID in the `creator_id` field to find all collection items that this person created.

```json
GET http://data.nma.gov.au/object?creator_id=12473
```

| Endpoint | Field | Use a.. | To retrieve... |
| --- | --- | --- | --- |
| `/object` | `creator_id` | party ID | Collection items created by this party
|           | `contributor_id` | party ID | Collection items that this party is associated with
|           | `spatial_id` | place ID | Collection items produced in, or associated with, this place
|           | `collection_id` | collection ID | Collection items in this collection
|           | `media_id` | media ID | Collection items that this media represents
|               | `isPartOf_object_id` | object ID | Child objects (that are part of this object)
|               | `hasPart_object_id` | object ID | The parent object (that this object is part of)
|               | `related_object_id` | object ID | Objects related to this object (NB the exact nature of the relationship is not specified; it means no more than "see also")
| `/narrative`  | `aggregates_object_id` | object id | Narratives that this object appears in
|               | `isAggregatedBy_narrative_id` | narrative ID | Objects that are mentioned in the narrative
|               | `isPartOf_narrative_id` | narrative ID | Child narratives (that are part of this narrative)
|               | `hasPart_narrative_id` | narrative ID | The parent narrative (that this narrative is part of)
| `/media`  | `media_object_id` | object id | Media (i.e. images) that depict this object
