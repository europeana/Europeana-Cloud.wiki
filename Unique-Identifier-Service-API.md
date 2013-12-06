# Calls

***

uniqueId/createCloudIdLocal?providerId=....&recordId=...
**Returns**
CloudId	
**Throws**
DATABASECONNECTIONERROR (500), RECORDEXISTS(409)
**Description**
Creates an eCloud Identifier (11 alphanumeric character id) and associates it with the providerId and recordId supplied. It reports database connection errors and duplicate record errors.

***

uniqueId/createCloudIdNoLocal?providerId=....
**Returns**
CloudId	
**Throws**
DATABASECONNECTIONERROR (500), RECORDEXISTS(409)
**Description**
Creates a local and an eCloud Identifier and associates them. The local identifier is created using the same algorithm (custom Base36) algorithm as the eCloud identifier, producing ids composed of 11 (currently) alphanumeric characters. The local identifier is generated, depending on the timestamp of request. It reports database connection errors and duplicate record errors.

***

uniqueId/getCloudId?providerId=...&recordId=...
**Returns**
CloudId
**Throws**
DATABASECONNECTIONERROR(500),RECORDDOESNOTEXIST(404)
**Description**	
Retrieves the CloudId of a record based on the provider identifier and the local record identifier

***

uniqueId/getLocalIds?cloudId=...
**Returns**
List<LocalId>
**Throws**
DATABASECONNECTIONERROR(500),GLOBALIDDOESNOTEXIST(404)
**Description**
Retrieves the local identifiers of a record based on the cloud identifier

***

uniqueId/getLocalIdsByProvider?providerId=...&start={recordId to start from}(optional)&to=...(optional)
**Returns**
List<LocalId>
**Throws**
DATABASECONNECTIONERROR(500),PROVIDERDOESNOTEXIST (404), RECORDSETEMPTY(404)
**Description**
Retrieves the local identifiers for a supplied provider. It supports pagination by specifying the record id to start the search from and the number of records to retrieve. Default "to" parameter is 10000

***

uniqueId/getCloudIdsByProvider?providerId=...&start={cloudId to start from}(optional)&to=... (optional)
**Returns**
List<CloudId>
**Throws**
DATABASECONNECTIONERROR(500),PROVIDERDOESNOTEXIST(404)	
**Description**
Retrieves the cloud identifiers for a supplied provider. It supports pagination by specifying the starting cloudId and the number of records to retrieve. Default "to" parameter is 10000

***
	
createMapping	"globalId:String
providerId:String
recordId:String"	STATUS.OK	"DATABASECONNECTIONERROR
GLOBALIDDOESNOTEXIST
PROVIDERDOESNOTEXIST
RECORDIDDOESNOTEXIST
IDHASBEENMAPPED"	"Create a mapping between a global identifier a provider identifier and a record identifier
returns: OK (0)
throws: Database connection error or provider id does not exist or the global identifier does not exist or the local identifier does not exist"	
createMappingsByOneProvider	"globalId:String
providerId:String
localIds:List<String>"	STATUS.OK	"DATABASECONNECTIONERROR
GLOBALIDDOESNOTEXIST
PROVIDERDOESNOTEXIST
RECORDIDDOESNOTEXIST"	"Create a mapping between a global identifier a provider identifier and a list of record identifiers
returns: OK (0)
throws: Database connection error or provider id does not exist or the global identifier does not exist or the local identifier does not exist"	
createMappingsByManyProviders	"globalId:String
recordMap:Map<String,String>"	STATUS.OK	"DATABASECONNECTIONERROR
GLOBALIDDOESNOTEXIST
PROVIDERDOESNOTEXIST
RECORDIDDOESNOTEXIST"	"Create a mapping between a list of global identifier a provider identifier and a list of record identifiers
returns: OK (0)
throws: Database connection error or provider id does not exist or the global identifier does not exist or the local identifier does not exist"	The key of the map is the provider id and the list the record ids
removeMappingByLocalId	"providerId:String
recordId:String"	STATUS.OK	"DATABASECONNECTIONERROR
PROVIDERDOESNOTEXIST
RECORDIDDOESNOTEXIST"	"Invalidate the mapping between a recordId and a global identifier
returns: OK (0)
throws: Database connection error or provider id does not exist or the local identifier does not exist"	
deleteGlobalId	globalId:String	STATUS.OK	"DATABASECONNECTIONERROR
GLOBALIDDOESNOTEXIST"	"Invalidate the global identifier and all the mappings assigned to id
throws Database connection error or global odentigier does not exist"	
					
"Suggestion: generic messages 1-100
db-specific errors 100-200
record-specific errors 200-300"					
Message Code	Arithmetic Code (REMOVED)	Description	Message	HTTP code	
OK		The operation finished successfully	The operation finished successfully	200	
GENERICERROR		Generic error not falling into any system specific category	"Generic Error Occurred with message: %s
local stackTrace"	500	
DATABASECONNECTIONERROR		The connection to the database failed	"The connection to the DB %s:%s/%s failed with error %s 
host,port,database,local stacktrace"	500	
RECORDEXISTS		Identifier exists already in the DB	"The identifier %s for provider id %s and record id %s already exists in the database
globalId,providerId,recordId"	409	
RECORDDOESNOTEXIST		Global Identifier for the supplied parameters does not exist	"A global identifier for provider id %s and record id %s does not exist
provider id, record id"	404	
GLOBALIDDOESNOTEXIST		Supplied Global Identifier does not exist	"The supplied global identifier %s does not exist
globalId"	404	
PROVIDERDOESNOTEXIST		The supplied provider id does not exist	"The supplied provider identifier %s does not exist
providerId"	404	
RECORDIDDOESNOTEXIST		The supplied record id does not exist	"The supplied record identifier %s does not exist
recordId"	404	
RECORDSETEMPTY		The provider does not have any records associated with it	The supplied provider %s does not have any records associated with it	404	
IDHASBEENMAPPED		The local identifier has already been mapped to a global identifier	The supplied %s id for provider %s has already been assigned to the global identifier %s	409	