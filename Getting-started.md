# Collection API

The National Museum of Australia's Collection API gives access to over 80,000 object records in the
Museum's collection including 20,000 images that are either in the Public Domain or available for use under a Creative Commons licence. Most of these objects can also be viewed on [Collection Explorer](http://collectionsearch.nma.gov.au/).

### Warning
The API contains names and images of deceased Aboriginal and Torres Strait Islander people. Some older records contain images and terms that are now considered inappropriate and do not reflect the views of the National Museum.

### Copyright

#### Data
The metadata records in the API are copyright to the Museum, but are made available as [Open Data](https://en.wikipedia.org/wiki/Open_data) under a Creative Commons [Attribution-NonCommercial (CC BY-NC 4.0) licence](https://creativecommons.org/licenses/by-nc/4.0/). This includes the labels, descriptions, etc. but not the media (see the next section). The metadata records may be used for any purpose (including commercially), *with* attribution to the National Museum of Australia.

#### Media
The Museum does not own copyright for all digital images or media in the API. Each record contains details of the media rights or media access licence available:

| Code | Rights or licence | Media usage |
| --------------- | - | - |
| [`Public Domain`](https://creativecommons.org/publicdomain/mark/1.0/) | Public Domain | Media may be used for any purpose (including commercially), no attribution is necessary |
| [`CC BY-SA 4.0`](https://creativecommons.org/licenses/by/4.0/) | Creative Commons commercial use | Media may be used for any purpose (including commercially), *with* attribution and any changes re-distributed under the same licence |
| [`CC BY-NC-SA 4.0`](https://creativecommons.org/licenses/by-nc/4.0/) | Creative Commons non-commercial use | Media may *only* be used non-commercially, *with* attribution and any changes re-distributed under the same licence
| [`All Rights Reserved`](http://rightsstatements.org/vocab/InC/1.0/) | All Rights Reserved | Media may *not* be used without permission of the copyright holder

If no media rights or licence is specified, then the media's copyright is [All Rights Reserved](http://rightsstatements.org/vocab/InC/1.0/) and the media may *not* be used without permission of the copyright holder.

# Basic API usage

## Collection API explorer

The best way to learn about our Collection API is to play with the Collection API Explorer. It shows you the available search options and builds an API URL for you. 

[Collection API Explorer](http://www.nma.gov.au/collections/our-apis/api-explorer)

## Access

You can use the API directly in your application or web browser without authentication:

https://data.nma.gov.au/object?title=bark

(If your browser asks you to save a file, you may need to install an extension
so you can view the API response directly in your browser, for example JSONView for
[Chrome](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc?hl=en) |
[Firefox](https://addons.mozilla.org/en-US/firefox/addon/jsonview/) |
[Safari](https://extensions.apple.com/details/?id=com.acrogenesis.jsonview-56Q494QF3L).)

### Rate limiting

The API is usable without authentication in small to medium applications - up to 1 request per second. Contact us if you need an API key for higher performance.

### Using an API key

The API can be accessed using an API key, which provides two advantages to the user:

* Rate limiting is not applied when using an API key
* An "internal" API key allows access to certain information restricted to public users

There are two ways to use an API key:

* The API key can be included as a parameter in the request URI, like so: `https://data.nma.gov.au/object/14693&apikey=XXXXX`; this is a convenience for testing requests using a browser.
* The recommended way to use an API key from code is to include the key as the value of an HTTP request header whose name is `apikey`.

[Register for an API key](http://www.nma.gov.au/collections/our-apis/register)

## API endpoints

##### Museum content
* [`/object`](https://data.nma.gov.au/object?title=*) - the museum catalogue plus images/media
* [`/narrative`](https://data.nma.gov.au/narrative?title=*) - narratives by Museum staff about featured topics

##### Details of related entities
* [`/party`](https://data.nma.gov.au/party?name=*) - people and organisations associated with collection items
* [`/place`](https://data.nma.gov.au/place?title=*) - locations associated with collection items
* [`/collection`](https://data.nma.gov.au/collection?title=*) - sub-collections within the museum catalogue
* [`/media`](https://data.nma.gov.au/media?id=*) - images and other media associated with collection items

Note: Museum content records (from `/object` and `/narrative`) include enough details for the basic display of collection items and their images, creators, names, places, etc. If you need more details you can make extra calls to the other endpoints.

## Responses

### Data formats

Each API endpoint provides two data formats:

##### Simple JSON
* Default data format
* A simple data structure using fields from common vocabularies: [Dublin Core](http://dublincore.org/documents/dcmi-terms/),
  [FOAF](http://xmlns.com/foaf/spec/), [OAI-ORE](http://www.openarchives.org/ore/vocabulary),
  and [schema.org](http://schema.org/)
* Use HTTP request header: `Accept: application/json`
* For debugging use query parameter: `?format=simple`

##### Linked Art JSON-LD
* A special version of JSON for [Linked Data](https://en.wikipedia.org/wiki/Linked_data)
* A rich data structure following the [Linked Art](https://linked.art/) profile of the museum-based
  [CIDOC-CRM](http://www.cidoc-crm.org/Version/version-6.2)
* Use HTTP request header: `Accept: application/ld+json`
* For debugging use query parameter: `?format=json-ld`

### Data object samples

#### Object

```json
GET https://data.nma.gov.au/object/14693

{
  "data": [
    {
      "id": "14693",
      "type": "object",
      "additionalType": [
        "Glass plate negatives"
      ],
      "title": "Glass plate negative - Bush scene, Bathurst Island, Northern Territory. The stringy-bark has had its bark removed for the purpose of constructing a canoe, photographed by Herbert Basedow, 1911",
      "collection": {
        "id": "2066",
        "type": "Collection",
        "title": "Dr Herbert Basedow collection"
      },
      "identifier": "1985.0060.3696",
      "medium": [
        {
          "type": "Material",
          "title": "Glass"
        },
        {
          "type": "Material",
          "title": "Photographic emulsion"
        }
      ],
      "extent": {
        "type": "Measurement",
        "length": 120,
        "width": 164,
        "unitText": "mm"
      },
      "description": "Reproduced by Basedow in 'Notes on the Natives of Bathurst Island, North Australia', \"Journal of the Royal Anthropological Institute\",  vol. XLIII, 1913, plate XII/1. Caption reads: 'Forest scene on Bathurst Island. From the stringy-barked eucalyptus on the left side of the picture, the bark has been removed for the purpose of making a canoe. Another tree, which has been similarly treated, is seen in the background, near the centre of the picture. In the foreground note a tall specimen of the zamia-palm (Cycas media).'",
      "physicalDescription": "Black and white glass plate negative. Caption: Bush scene. The stringy-bark (Eucalyptus tetradonta) has had its bark removed for the purpose of constructing a canoe, as has the tree in the centre background. Note the zamia (Cycas media) in the foreground.",
      "creator": [
        {
          "id": "81115",
          "type": "Person",
          "title": "Dr Herbert Basedow",
          "roleName": "Photographer",
          "interactionType": "Production"
        }
      ],
      "spatial": [
        {
          "id": "80110",
          "type": "Place",
          "title": "Australia",
          "roleName": "Place designed",
          "interactionType": "Production",
          "geo": "-25,133"
        },
        {
          "id": "80110",
          "type": "Place",
          "title": "Australia",
          "roleName": "Place depicted"
        }
      ],
      "temporal": [
        {
          "type": "Event",
          "title": "1911",
          "startDate": "1911",
          "endDate": "1911",
          "roleName": "Date photographed",
          "interactionType": "Production"
        },
        {
          "type": "Event",
          "title": "1911",
          "startDate": "1911",
          "endDate": "1911",
          "roleName": "Date photographed"
        }
      ],
      "hasVersion": [
        {
          "id": "MA22994856",
          "type": "StillImage",
          "identifier": "http://data.nma.gov.au/media/MA22994856#",
          "rights": "https://creativecommons.org/publicdomain/mark/1.0/",
          "rightsTitle": "Public Domain",
          "hasVersion": [
            {
              "type": "StillImage",
              "version": "large image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderiv3/Working%20Masters/nma.img-ci20082027-096-wm-vs2_o3.jpg"
            },
            {
              "type": "StillImage",
              "version": "preview image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivW/PH2027/Collection/Working%20Masters/nma_22994856.jpg"
            },
            {
              "type": "StillImage",
              "version": "thumbnail image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivT/PH2027/Collection/Working%20Masters/nma_22994856.jpg"
            }
          ]
        },
        {
          "id": "MA22993676",
          "type": "StillImage",
          "identifier": "http://data.nma.gov.au/media/MA22993676#",
          "rights": "https://creativecommons.org/publicdomain/mark/1.0/",
          "rightsTitle": "Public Domain",
          "hasVersion": [
            {
              "type": "StillImage",
              "version": "large image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderiv3/Working%20Masters/nma.img-ci20082027-096-wm-vs1_o3.jpg"
            },
            {
              "type": "StillImage",
              "version": "preview image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivW/PH2027/Collection/Working%20Masters/nma_22993676.jpg"
            },
            {
              "type": "StillImage",
              "version": "thumbnail image",
              "identifier": "http://collectionsearch.nma.gov.au/nmacs-image-download/piction/dams_data/prodderivT/PH2027/Collection/Working%20Masters/nma_22993676.jpg"
            }
          ]
        }
      ],
      "_meta": {
        "modified": "2018-06-07",
        "issued": "2008-10-14",
        "hasFormat": "http://collectionsearch.nma.gov.au/object/14693",
        "copyright": "Copyright National Museum of Australia / CC BY-NC",
        "licence": "https://creativecommons.org/licenses/by-nc/4.0/"
      }
    }
  ]
}
```

#### Narrative

```json
GET https://data.nma.gov.au/narrative/2462

{
  "data": [
    {
      "id": "2462",
      "type": "narrative",
      "additionalType": [
        "Collection Explorer publish",
        "collection (object grouping)"
      ],
      "title": "Bark Paintings",
      "isPartOf": [
        {
          "id": "2429",
          "type": "narrative",
          "title": "Mediums"
        }
      ],
      "aggregates": [
        {
          "id": "147360",
          "type": "object",
          "title": "Djangawu Ritual Story, by Roy Dadaynga Marika.",
          "_meta": {
            "hasFormat": "http://collectionsearch.nma.gov.au/object/147360"
          }
        },
        {
          "id": "145787",
          "type": "object",
          "title": "Djilaybunyamurr, a painting by Jonny Bulun Bulun",
          "_meta": {
            "hasFormat": "http://collectionsearch.nma.gov.au/object/145787"
          }
        }
      ],
      "_meta": {
        "modified": "2018-03-21",
        "copyright": "Copyright National Museum of Australia / CC BY-NC",
        "licence": "https://creativecommons.org/licenses/by-nc/4.0/"
      }
    }
  ]
}
```

#### Party

```json
GET https://data.nma.gov.au/party/12473

{
  "data": [
    {
      "id": "12473",
      "type": "party",
      "name": "Mildred M. Turner",
      "givenName": "Mildred",
      "middleName": "Mary",
      "familyName": "Turner",
      "alternativeNames": [
        "Mildred Mary Raymond"
      ],
      "gender": "female"
    }
  ]
}
```

#### Place

```json
GET https://data.nma.gov.au/place/1489

{
  "data": [
    {
      "id": "1489",
      "type": "place",
      "title": "Yirrkala, East Arnhem Land, Northern Territory, Australia",
      "geo": "-12.2528,136.892"
    }
  ]
}
```

#### Collection

```json
GET https://data.nma.gov.au/collection/2066

{
  "data": [
    {
      "id": "2066",
      "type": "collection",
      "title": "Dr Herbert Basedow collection"
    }
  ]
}
```

### Common fields

##### Simple JSON

Field | Type   | Description | Example |
---   | ---    | ---         | ---     |
id    | int    | Persistent internal ID | `12345` |
type  | string | The entity type | `object`, `party` |
title | string | The entity label  | `Bark canoe` |
_meta | object | Metadata record attributes | `{modified:"2018-04-20"}` |

# Searching

Specify your query terms in the `text` query string parameter.

```json
GET https://data.nma.gov.au/object?text=bark

{
  "data": [
    {
      "id": "20761",
      "type": "object",
      "additionalType": [
        "Bark paintings"
      ],
      "title": "Bark painting",
      "collection": {
        "id": "2214",
        "type": "Collection",
        "title": "J Davidson collection no. 3"
      },
      "identifier": "1985.0259.0134",
      …
      "_meta": {
        "modified": "2018-07-09",
        "issued": "2013-06-19",
        "hasFormat": "http://collectionsearch.nma.gov.au/object/20761",
        "copyright": "Copyright National Museum of Australia / CC BY-NC",
        "licence": "https://creativecommons.org/licenses/by-nc/4.0/"
      }
    },
    {
      "id": "50889",
      "type": "object",
      "additionalType": [
        "Baskets"
      ],
      "title": "Basket made of a malleable bark or paper bark",
      "collection": {
        "id": "1254",
        "type": "Collection",
        "title": "Reverend and Mrs Fenn collection no. 2"
      },
      "identifier": "1992.0039.0025",
      …
      "_meta": {
        "modified": "2018-06-18",
        "issued": "2007-02-01",
        "hasFormat": "http://collectionsearch.nma.gov.au/object/50889",
        "copyright": "Copyright National Museum of Australia / CC BY-NC",
        "licence": "https://creativecommons.org/licenses/by-nc/4.0/"
      }
    }
  ],
  "meta": {
    "results": 2410
  },
  "links": {
    "next": "object?text=bark&offset=50"
  }
}
```

### Basic query syntax

| Query type | Example |
| --- | --- |
| Keyword | `?text=bark`
| Phrase | `?text="bark painting"`
| All words (and) | `?text=bark painting`
| Any words (or) | `?text=bark&text=wood`
| Wildcards | `?text=paint*`
| | `?modified=2018-04-*`
| Field search | `?title=bark&collection="Ruth Oldfield"`

#### Searchable fields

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

#### Date fields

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

#### Measurements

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

#### Reverse-searchable fields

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

### Results count

The number of results found for your query appears in an HTTP response header `Result-Count` and in the `meta` field in the JSON response.

```
GET https://data.nma.gov.au/object?text=bark

Result-Count: 2410

{
  "data": [
     …
  ],
  "meta": {
    "results": 2410
  },
  "links": {
    "next": "object?text=bark&offset=50"
  }
}
```

### Pagination

You can retrieve large result sets in chunks by making multiple requests to retrieve
each 'page'. Use the `offset` and `limit` query string parameters.

* [`/object?title=bark&offset=0&limit=10`](https://data.nma.gov.au/object?title=bark&offset=0&limit=10) - page 1
* [`/object?title=bark&offset=10&limit=10`](https://data.nma.gov.au/object?title=bark&offset=10&limit=10) - page 2

Notes:
* `offset` starts from `0`
* `limit` defaults to `50`, and has a maximum value of `100`
* the query response includes an HTTP header `Link` containing a pre-built link to follow to retrieve the next page of results:

```
GET https://data.nma.gov.au/object?text=bark&offset=40&limit=10

Result-Count: 2091
Link: <object?text=bark&offset=50&limit=10>; rel=next
```

See [Harvesting in bulk from the Collection API](Harvesting-in-bulk-from-the-Collection-API) for more about retrieving multiple pages of data.

### Sorting

Search query results are presented in relevance order (the closest matches appear first).

You can choose a different order by adding a `sort` query string parameter with the field to sort on (see below) and in which direction: `asc`-ending or `desc`-ending. Use a space before the direction (as either `+` or `%20`).

```json
GET https://data.nma.gov.au/object?text=bark&sort=title_sort+asc
```

Note: If a record is missing a value for the field you choose to sort on, then it is removed from the results during re-sorting.

| Endpoint     | Sort field | Sorts on... |
| ---          | --- | --- |
| `/object`    | \[none\] | Query relevance (default)
|              | `title_sort` | Collection item labels
|              | `modified_sort` | Dates when records were last modified in the museum catalogue
| `/narrative` | \[none\] | Query relevance (default)
|              | `title_sort` | Narrative labels
|              | `modified_sort` | Dates that records were last modified in the museum catalogue
| `/place`     | \[none\] | Query relevance (default)
|              | `title_sort` | Names of locations, e.g. `Victoria, Australia`
| `/collection` | \[none\] | Query relevance (default)
|               | `title_sort` | Collection names