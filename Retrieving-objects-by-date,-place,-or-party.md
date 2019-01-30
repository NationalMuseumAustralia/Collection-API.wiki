It is possible to search for objects in the Museum which are related to particular places, people, organisations, or dates. 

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

Objects are also indexed with associated places, in the `spatial` field. This field contains the name of the associated, along with type of spatial association. To find objects associated with the Queensland locality Springsure, search the `spatial` field for "Springsure":

https://data.nma.gov.au/object?spatial=Springsure

To find objects _collected_ in Springsure, you can include the world "collected" in your search.

https://data.nma.gov.au/object?spatial=collected+Springsure

# Searching for objects by date

Objects are also indexed by the dates of associated events; particularly the event in which the object was created, but also including other types of events such as when the object changed hands, or was first exhibited publicly.

The date of such events is encoded in the field `temporal_date`, as a *range* of dates which may cover a single day, or may cover a year or more, depending on the type of event and how precisely the details of the event are known to the Museum. Typically you would be interested in a particular date, and you would search for objects where your date fell within the objects' date ranges.

TODO complete date searching, with examples
