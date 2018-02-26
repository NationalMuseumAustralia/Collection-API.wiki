## SITES
|field|description|useful|
|-----|-----------|------|
|IRN | Emu record number|yes|
|SummaryData |Emu summary data. Is this useful? I think it isn’t and I might drop it, you’re better calculating your own without the commas if need be|no?|
|LocOcean_tab||yes|
|LocContinent_tab||yes|
|LocCountry_tab||yes|
|LocProvinceStateTerritory_tab||yes|
|LocDistrictCountyShire_tab||yes|
|LocTownship_tab||yes|
|LocNearestNamedPlace_tab||yes|
|LocSpecialGeographicUnit_tab||yes|
|LatCentroidLatitude0||yes?|
|LatCentroidLongitude0||yes?|
|LatCentroidLatitudeDec_tab||yes?|
|LatCentroidLongitudeDec_tab||yes?|

## Parties

|field|description|useful?|
|-----|-----------|-------|
|IRN|party id|yes|
|SummaryData|Is this useful? If not remove|?|
|NamPartyType|"Person" or "Organisation"|yes|
|(when record type is person)||
|NamFirst||yes|
|NamMiddle|||yes|
|NamLast|||yes|
|NamFullName|||yes|
|NamOtherNames_tab|(container element)|yes|
|► NamOtherName||yes|
|(when type is organisation)|
|NamOrganisation||yes|

## Objects
|field|description|
|-----|-----------|
|irn||
|TitObjectTitle|
|TitObjectNumber|
|TitObjectName|
|TitObjectType|
|PhyDescription| Object physical description|
|TitCollectionTitle| Collection Title|
|PhyContentDescription| More contextual data on object|
|CreProvenance| Labelled Educational Significance in the Emu frontend, more contextual data|
|StaNmaSOSPublic|Two paragraph Statement of Significance|
|AssParentObjectRef| IRN of parent record if exists|
|WebReleaseDate| Date the record was released to Collection Explorer|
|InwardLoan|If object is a loan or not|
|WebProject_tab| Table of data from Wed Admin tab for projects the record is associated with|
|PhyRegistrationLength|
|PhyRegistrationHeight|
|PhyRegistrationWidth|
|PhyRegistrationDepth|
|PhyRegistrationDiameter|
|PhyRegistrationWeight|
|PhyRegistrationUnitLength|
|PhyRegistrationUnitWeight|
|PhyMaterials_tab|Materials nested table|
|AcsCCStatus | Creative Commons status, possible values being:
* Public Domain
* Creative Commons Commercial Use
* Creative Commons Non-commercial Use
* Restricted
* Undetermined|
|AcsCCRestrictionReason | Creative Commons restriction reason|
|AcsAPI_tab| Api Flags|
|WebLargeImageReleased|If we should show 640x640 on CE, might have to investigate why we have this field and it’s function|
|RelRelatedObjects|(container element)|
|► RelRelatedObjectsRef_tab .irn||
|► RelRelatedObjectsRef_tab .AcsAPI_tab||
|► RelRelatedObjectsRef_tab .AdmPublishWebNoPassword|(Related objects fields, included their web status so Conal can determine if it should be linked to) Is that redundant since the related object's own object record will include it anyway?|
|► ProdPerson|(container element)|
|► ProPersonRef_tab.NamFullName||
|► ProPersonRef_tab.SummaryData||
|► ProPersonRef_tab.irn||
|► ProPersonType_tab||
|► ProPersonNotes_tab||
|► ProPersonKey_tab| Is Summary data useful if we have IRN reference to Parties module? Answer: not useful|
|AssPerson|(container element)|
|► AssPersonRef_tab.NamFullName||
|► AssPersonRef_tab.SummaryData||
|► AssPersonRef_tab.irn||
|► AssPersonType_tab||
|► AssPersonNotes_tab||
|► AssPersonKey_tab|Is Summary data useful if we have IRN reference to Parties module? Answer: not useful|
|ProdPlace|(container element)|
|► ProPlaceRef_tab.irn||
|► ProPlaceRef_tab.SummaryData||
|► ProPlaceType_tab||
|► ProPlaceNotes_tab||
|► ProPlaceKey_tab||
|AssPlace|(container element)|
|► AssPlaceRef_tab.irn||
|► AssPlaceRef_tab.SummaryData||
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
|► AssDate0||
|► AssDateType_tab||
|► AssEarliestDate0||
|► AssLatestDate0||
|► AssDateNotes_tab||
|► AssDateKey_tab||
|WebLinks|(container element)|
|► NotText0||
|► NotType_tab| List of notes of type ‘Web Link’ put into the objects ‘Notes’ tab|
|HasEmuImage|If the record has at least one web released image|
|Location|(container element)|
|LocCurrentLocationRef .LocLevel1||
|LocCurrentLocationRef .LocLevel2||
|LocCurrentLocationRef .LocLevel3||
|LocCurrentLocationRef .LocLevel4||
|LocCurrentLocationRef .LocLevel5||
|LocCurrentLocationRef .LocLevel6||
|LocCurrentLocationRef .LocLevel7]| Location to seven levels|
|CE|collection explorer|
|AdmDateModified|Date the record was modified in Emu|yes|
|AdmPublishWebNoPassword| If the record is published on Collection Explorer. Use to determine if you should show a URL to the object on CE|
|WebMedia|if images are attached it lists the details , can either be a 200x200px and a 640x640 or just a 200x200px. We could look at outputting higher res if it exists and people are in agreeance|

