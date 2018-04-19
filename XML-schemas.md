## SITES
|field|description|
|-----|-----------|
|IRN | Emu Sites record number|
|LocOcean_tab|Ocean
|LocContinent_tab|Continent
|LocCountry_tab|Country
|LocProvinceStateTerritory_tab|State, territory or shire
|LocDistrictCountyShire_tab|District, county or shire
|LocTownship_tab|City, town or suburb 
|LocNearestNamedPlace_tab|Feature or locality
|LocSpecialGeographicUnit_tab|Natural feature e.g river, rock, mountain
|LatCentroidLatitude0|Latitude - DMS
|LatCentroidLongitude0|Longitude - DMS
|LatCentroidLatitudeDec_tab|Latitude - Decimal
|LatCentroidLongitudeDec_tab|Longitude - Decimal

## Parties

|field|description|
|-----|-----------|
|IRN|Emu Parties record number|
|NamPartyType|"Person" or "Organisation"|
|(when record type is "Person")||
|NamFirst|First name|
|NamMiddle|Middle name|
|NamLast|Last name|
|NamFullName|Full name with title and designations|
|NamOtherNames_tab|(container element)|
|► NamOtherName|Any other recorded names|
|(when type is "Organisation")|
|NamOrganisation|Organisation name|

## Objects
|field|description|
|-----|-----------|
|irn|Emu Catalogue record number|
|TitObjectTitle|Title of the object
|TitObjectNumber|Object accession number
|TitObjectName|Type of object e.g. hats, paintings, cars
|TitSecondaryObjectType|If the object has multiple purposes it could have a secondary type categorisation
|TitObjectType|
|PhyDescription| Object physical description|
|TitCollectionTitle| Collection Title|
|PhyContentDescription| More contextual data on object|
|CreProvenance| Labelled Educational Significance in the Emu frontend, more contextual data|
|StaNmaSOSPublic|Two paragraph Statement of Significance|
|AssParentObjectRef| IRN of parent record (if a part)|
|WebReleaseDate| Date the record was released to Collection Explorer|
|InwardLoan|If object is a loan or not|
|WebProject_tab||
|PhyRegistrationLength|Length
|PhyRegistrationHeight|Height
|PhyRegistrationWidth|Width
|PhyRegistrationDepth|Depth
|PhyRegistrationDiameter|Diameter
|PhyRegistrationWeight|Weight
|PhyRegistrationUnitLength|The units the dimensions are in (e.g mm)
|PhyRegistrationUnitWeight|The units the weight is in (e.g. kgs)
|PhyMaterials_tab|Materials nested table|
|AcsCCStatus | Creative Commons status. Set values being: Public Domain, Creative Commons Commercial Use, Creative Commons Non-commercial Use, Restricted, Undetermined|
|AcsCCRestrictionReason | Creative Commons restriction reason|
|AcsAPI_tab| Api Flags|
|RigCreditLine2| Acknowledgements for the object could be a donor, cultural gifts etc. 
|WebLargeImageReleased|If we should show 640x640 on CE, might have to investigate why we have this field and it’s function|
|RelRelatedObjects|(container element)|
|► RelRelatedObjectsRef_tab.irn|Object IRN of the related object|
|► RelRelationship_tab|The relationship of the related object to the current object |
|► RelReference_Tab| Usage TBA|
|► RelRelatedObjectsRef_tab.AcsAPI_tab|API flags for the related object|
|► RelRelatedObjectsRef_tab. AdmPublishWebNoPassword|(Related objects fields, included their web status so Conal can determine if it should be linked to) Is that redundant since the related object's own object record will include it anyway?|
|ProdPerson|(container element)|
|► ProPersonRef_tab.irn|IRN for the related Parties record|
|► ProPersonType_tab|The of party, e.g maker, photographer, builder|
|► ProPersonNotes_tab|Notes about the production party|
|► ProPersonKey_tab|The production party key|
|AssPerson|(container element)|
|► AssPersonRef_tab.irn|IRN for the related Parties record|
|► AssPersonType_tab||
|► AssPersonNotes_tab|Notes about the associated party|
|► AssPersonKey_tab|The associated party key|
|ProdPlace|(container element)|
|► ProPlaceRef_tab.irn||
|► ProPlaceType_tab||
|► ProPlaceNotes_tab||
|► ProPlaceKey_tab||
|AssPlace|(container element)|
|► AssPlaceRef_tab.irn||
|► AssPlaceType_tab||
|► AssPlaceNotes_tab||
|► AssPlaceKey_tab]||
|ProdDate|(container element)|
|► ProDate0||
|► ProDateType_tab||
|► ProEarliestDate0||
|► ProLatestDate0||
|► ProDateNotes_tab||
|► ProDateKey_tab||
|AssDate|(container element)|
|► AssDate0|Associated date|
|► AssDateType_tab|The type of date e.g. how the date relates to the object|
|► AssEarliestDate0|Earliest associated date|
|► AssLatestDate0|Latest associated date|
|► AssDateNotes_tab|Notes about the associated date|
|► AssDateKey_tab||
|WebLinks|(container element)|
|► NotText0|URL to any related links or references|
|► NotType_tab| List of notes of type ‘Web Link’ put into the objects ‘Notes’ tab|
|OnDisplay|Whether the object is on display at the Musuem|
|DisplayGallery|Which of the Museum's galleries the object is on display in|
|Location|(container element)|
|LocCurrentLocationRef .LocLevel1|1st level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel2|2nd level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel3|3rd level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel4|4th level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel5|5th level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel6|6th level of the object location hierarchy|
|LocCurrentLocationRef .LocLevel7|7th level of the object location hierarchy|
|WebFeatureItem|Yes/No field - denotes if it's an item of interest. Could be used to display object on a homepage|
|AdmDateModified|Date the record was last modified in Emu|
|AdmPublishWebNoPassword| Yes/No field - used to identify if the object is published on Collection Explorer|
|HasEmuImage|If the object has at least one image release to the web|
|WebMedia|if images are attached it lists the details , can either be a 200x200px and a 640x640 or just a 200x200px. We could look at outputting higher res if it exists and people are in agreeance|

