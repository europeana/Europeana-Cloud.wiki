# Calls

***

uniqueId/createCloudIdLocal?providerId=....&recordId=...  
**Method**  
GET  
**Returns**  
CloudId  
**Throws**  
DATABASECONNECTIONERROR (500), RECORDEXISTS(409)  
**Description**  
Creates an eCloud Identifier (11 alphanumeric character id) and associates it with the providerId and recordId supplied. It reports database connection errors and duplicate record errors.

***

uniqueId/createCloudIdNoLocal?providerId=...  
**Method**  
GET  
**Returns**  
CloudId	 
**Throws**  
DATABASECONNECTIONERROR (500), RECORDEXISTS(409)  
**Description**  
Creates a local and an eCloud Identifier and associates them. The local identifier is created using the same algorithm (custom Base36) algorithm as the eCloud identifier, producing ids composed of 11 (currently) alphanumeric characters. The local identifier is generated, depending on the timestamp of request. It reports database connection errors and duplicate record errors.

***

uniqueId/getCloudId?providerId=...&recordId=...  
**Method**  
GET  
**Returns**  
CloudId  
**Throws**  
DATABASECONNECTIONERROR(500),RECORDDOESNOTEXIST(404)  
**Description**	 
Retrieves the CloudId of a record based on the provider identifier and the local record identifier

***

uniqueId/getLocalIds?cloudId=...  
**Method**  
GET  
**Returns**  
List::LocalId  
**Throws**  
DATABASECONNECTIONERROR(500),GLOBALIDDOESNOTEXIST(404)  
**Description**  
Retrieves the local identifiers of a record based on the cloud identifier

***

uniqueId/getLocalIdsByProvider?providerId=...&start={recordId to start from}(optional)&to=...(optional)  
**Method**  
GET  
**Returns**  
List::LocalId  
**Throws**  
DATABASECONNECTIONERROR(500),PROVIDERDOESNOTEXIST (404), RECORDSETEMPTY(404)  
**Description**  
Retrieves the local identifiers for a supplied provider. It supports pagination by specifying the record id to start the search from and the number of records to retrieve. Default "to" parameter is 10000

***

uniqueId/getCloudIdsByProvider?providerId=...&start={cloudId to start from}(optional)&to=... (optional)  
**Method**  
GET  
**Returns**  
List::CloudId  
**Throws**  
DATABASECONNECTIONERROR(500),PROVIDERDOESNOTEXIST(404)  
**Description**  
Retrieves the cloud identifiers for a supplied provider. It supports pagination by specifying the starting cloudId and the number of records to retrieve. Default "to" parameter is 10000

***
	
uniqueId/createMapping?cloudId=...&providerId=...&recordId=...  
**Method**  
GET  
**Returns**  
HTTP-OK  
**Throws**  
DATABASECONNECTIONERROR(500),GLOBALIDDOESNOTEXIST(404),PROVIDERDOESNOTEXIST(404),RECORDIDDOESNOTEXIST(404),ID_HAS_BEEN_MAPPED(409)  
**Description**  
Create a mapping between a cloud identifier a provider identifier and a record identifier

***

uniqueId/removeMappingByLocalId?providerId=...&recordId=...  
**Method**  
DELETE  
**Returns**  
HTTP-OK  
**Throws**  
DATABASECONNECTIONERROR(500),PROVIDERDOESNOTEXIST(404),RECORDIDDOESNOTEXIST(404)  
**Description**  
Invalidate the mapping between a recordId and a cloud identifier

***

uniqueId/deleteGlobalId?cloudId=...  
**Method**  
DELETE  
**Returns**  
HTTP-OK  
**Throws**  
DATABASECONNECTIONERROR(500),GLOBALIDDOESNOTEXIST(404)  
**Description**  
Invalidate the cloud identifier and all the mappings assigned to id

## Response Structure
**CloudId**  
JSON  
`{  
  id:...  
  localId: {  
    localId:...  
    providerId:...  
  }  
}  
`