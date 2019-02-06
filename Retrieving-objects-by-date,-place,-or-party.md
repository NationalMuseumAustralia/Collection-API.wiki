It is possible to search for objects in the Museum which are related to particular places, people, organisations, or dates. 

Note, however, that these places, people, and dates may relate to the collection objects in different ways; they may be the places where the object was created or was found or used; they may be the people who created them or commissioned their creation; they may be the dates they were created or the dates they were put on display or the dates of events which the objects commemorate. Although the data you can retrieve using the API does distinguish these different cases, the search fields provided in the API do not always. 

* The API provides a `creator` field for the people who created an object, and a `contributor` field for all other people related to the object in any other way. 
* The API treats all dates equally, whether creation dates or otherwise, and treats all places equally, whether they are the places that objects were created, or places related to the objects in any other way. This means that e.g. if you wish to find only objects which were *created* on a particular year, you will need to search for objects related to that year, and then filter the resulting list yourself by selecting only the records for which the date is a *creation* date rather than some other kind of date. In the JSON-LD format, production places and dates can be found in `produced_by`, whereas in the "simple" format, production dates can be found in the `Temporal` field with an `InteractionType` of `Production`, and production places can be found in the `Spatial` field with an `InteractionType` of `Production`.

# Search by creator 

To search for the creator of an object, use the `creator` search field. This field contains the creator's name, as well as any specific role such as "painter", "sculptor", etc.

To find objects which were designed by Teddy Tinling, search the `creator` field for "Teddy Tinling designer":

https://data.nma.gov.au/object?creator=Teddy+Tinling+designer

To find objects which were made by Teddy Tinling, search the `creator` field for "Teddy Tinling maker":

https://data.nma.gov.au/object?creator=Teddy+Tinling+maker

To find objects in which Teddy Tinling played any creative role, search the `creator` field for "Teddy Tinling":

https://data.nma.gov.au/object?creator=Teddy+Tinling

# Search by other type of contributor

Separately, you can search for objects by the name of a person who "contributed" to the object, without being its creator. To search for objects in which Pope John Paul II was a contributor, use the `contributor` search field:

https://data.nma.gov.au/object?contributor=Pope+John+Paul+II

As with the `creator` search field, the `contributor` field may include the role of the contributor (such as "user" or "owner"), though it's often just "associated person".

# Searching for objects by place

Objects are also indexed with associated places, in the `spatial` field. This field contains the name of the associated place, along with type of spatial association. To find objects associated with the Queensland locality Springsure, search the `spatial` field for "Springsure":

https://data.nma.gov.au/object?spatial=Springsure

To find objects _collected_ in Springsure, you can include the world "collected" in your search.

https://data.nma.gov.au/object?spatial=collected+Springsure

# Searching for objects by date

Objects are also indexed by the dates of associated events; particularly the event in which the object was created, but also including other types of events such as when the object changed hands, or was first exhibited publicly.

The date of such events is encoded in the field `temporal_date`, as a *range* of dates which may cover a single day, or may cover a year or more, depending on the type of event and how precisely the details of the event are known to the Museum. Typically you would be interested in a particular date, and you would search for objects where your date fell within the objects' date ranges.

To search for objects relating to the year 1769, you can search the `temporal_date` field for the value `1769`:

https://data.nma.gov.au/object?temporal_date=1769

Note that the results of this query will include records which are missing a start date and whose end date falls after 1769 (i.e. objects which have a date range such as `- 1919`. To exclude objects which are missing start or end dates, you will need to filter the data you have retrieved to exclude records with no `startDate` or `endDate` field within their `temporal` object.