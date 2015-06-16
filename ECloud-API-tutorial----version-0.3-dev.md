***Consistent with API ver 0.3-snapshot (20.03.2015)***

This document will guide you through set of basic operations in Europeana Cloud (eCloud). It doesn't cover all the functionalities. For further information please read the API documentation. 



**To start with this tutorial you have to have an user account. Please ask eCloud admin to create one for you.**

Europeana Cloud consists of set of REST services which you can interact with using their HTTP or Java API. In this tutorial you would use Unique Identifiers Service (UIS), Metadata and Content Service (MCS) and Data Lookup Service (DLS). 

UIS is responsible for managing unique identifiers related operations. It also allows users to create and retrieve data providers entries.

MCS is the main component of eCloud. It is the storage component which is able to create, store and retrieve records. 

DLS provides the search functionality for eCloud records. You can search for records and limit the results with a set of parameters.

## Table of contents 

1. [Creating data provider](#creating-data-provider)
 * [REST API](#creating-data-provider-using-rest-api)
 * [Java API](#creating-data-provider-using-java-api)
2. [Adding data to eCloud](#adding-data-to-ecloud)
 * [Creating cloud identifier](#creating-cloud-identifier)
    * [REST API](#creating-cloud-identifier-using-rest-api)
    * [Java API](#creating-cloud-identifier-using-java-api)
 * [Creating a record](#creating-a-record)
    * [Creating representations](#creating-representations)
      * [REST API](#creating-representations-using-rest-api)
      * [JAVA API](#creating-representations-using-java-api)
 * [Adding files to representations](#adding-files-to-representations)
      * [REST API](#adding-files-to-representation-using-rest-api)
      * [JAVA API](#adding-files-to-representation-using-java-api)
    * [Creating versions](#creating-versions)
      * [REST API](#creating-versions-using-rest-api)
      * [JAVA API](#creating-versions-using-java-api)
    * [Persisting versions](#persisting-versions)
      * [REST API](#persisting-versions-using-rest-api)
      * [JAVA API](#persisting-versions-using-java-api)
  * [Deleting data](#deleting-data)
    * [Deleting versions](#deleting-versions)
      * [REST API](#deleting-versions-using-rest-api)
      * [JAVA API](#deleting-versions-using-java-api)
  * [Creating datasets](#creating-datasets)
    * [Assigning versions to datasets](#assigning-versions-to-datasets)
      * [REST API](#assigning-versions-to-datasets-using-rest-api)
      * [JAVA API](#assigning-versions-to-datasets-using-java-api)
    * [Viewing dataset contents](#viewing-dataset-contents)
      * [REST API](#viewing-dataset-contents-using-rest-api)
      * [JAVA API](#viewing-dataset-contents-using-java-api)
    * [Removing the assignment](#removing-the-assignment)
      * [REST API](#removing-the-assignment-using-rest-api)
      * [JAVA API](#removing-the-assignment-using-java-api)
3. [Permissions](#permissions)

#Creating data provider
Only data providers can upload data to eCloud. Let's start with creating one. 


***

######Creating data provider using REST API

Data Provider eCloud entry might be created using POST HTTP request to Unique Identifiers Service (UIS)

You have to provide an unique identifier for your provider and specify it in providerId parameter - `exampleProvider `in our example. You can specify additional properties and send them as `JSON` in `data` block.
You also have to provide your user credentials.

```bash
curl -X POST -H "Content-Type: application/json" --user user:password -d '{
    "organisationWebsiteURL": "example.com",
    "officialAddress" : "address@example.com",
    "digitalLibraryURL" : "example.com/library",
    "organisationName": "Example",
    "remarks": "example remarks",
    "contactPerson": "John example"
}' -i http://ecloud.example.com/uis/data-providers?providerId=exampleProvider
```
You should get a response with 200 HTTP code (created).

Now we can check how `exampleProvider` looks like in eCloud.


```bash
curl -X GET  -H "Accept: application/json" --user user:password -i http://ecloud.example.com/uis/data-providers/exampleProvider
```

The response should look like this:

```bash
{
"id":"exampleProvider",
"partitionKey":-1322970774,
"properties":{
  "contactPerson":"John example",
  "digitalLibraryURL":"example.com/library",
  "officialAddress":"address@example.com",
  "organisationName":"Example",
  "organisationWebsiteURL":"example.com",
  "remarks":"example remarks"
  }
}
```

***


######Creating data provider using Java API
The `UISClient` must be initialized as the first step. You have to provide your user credentials.

```java
UISClient uisClient = new UISClient("http//ecloud.example.com", "user", "password");
```

First create `DataProviderProperties` with information about some provider (name, website, etc).

```java
DataProviderProperties providerProperties = new DataProviderProperties( "example.com","address@example.com",
"example.com/library","Example","example remarks", "John example");
```
Create the `Provider`

```java
uisClient.createProvider("exampleProvider", providerProperties);
```

To retrieve provider object call:
```java
uisClient.getDataProvider(exampleProvider);
```

***



#Adding data to eCloud.
Let's assume that we have a metadata record in XML file and a an image in TIFF file. We also have a corresponding miniature in PNG file. All the files describe one digital object so in eCloud they should exist inside of single record. XML, TIFF and PNG files are different representations of this record. 

In eCloud every record has a unique identifier which can be retrieved from Unique Identifiers Service. You should create one for our record. 

## Creating cloud identifier
Every eCloud record has to have an unique identifier. It is possible to create a mapping between a local identifier from data provider internal system and eCloud cloud identifier. 


***

######Creating cloud identifier using REST API

Send a POST request to UIS service and provide your data provider and local identifier as parameters.
```bash
http://ecloud.example.com/uis/cloudIds?recordId=exampleLocalRecord&providerId=exampleProvider
```

The response should contain the mapping between the local record and the newly created identifier - `9H9WXX872WL`:
```JSON
{
   "id": "9H9WXX872WL",
   "localId": {
      "providerId": "exampleProvider",
      "recordId": "exampleLocalRecord"
   }
}
```

You can also check another cloudIds associated with our `exampleProvider`. Let's send a GET request:
```bash
curl -X GET  -H "Accept: application/json" --user user:password -i http://ecloud.example.com/uis/data-providers/exampleProvider/cloudIds
```
In the response we should get a list of all cloud identifiers assigned to our provider. 

***

######Creating cloud identifier using Java API

```java
// provide "exampleProvider" created in the previous step)
CloudId cloudId = uisClient.createCloudId("providerId");
```

You can also check another cloudIds associated with our `exampleProvider`. 
```java
ResultSlice<CloudId> cloudIds=  getCloudIdsByProvider(exampleProvider);
```
In the response we should get a list of all cloud identifiers assigned to our provider. 
***

Now you can fill eCloud with some data.

## Creating a record

ECloud record is a logic structure identified by cloud identifier which consists of one or many representations. Record represents a digital object and representations stand for different forms of this object e.g. a metadata record, a high resolution image, a thumbnail etc.

### Creating representations

* * *

######Creating representations using REST API

Let's insert our data into eCloud. We have to different files that we want to send to eCloud. Each of them will be stored in a different representation of the same record. To create a representation send a POST providing a name for your representation:

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/TIFF
```

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/thumbnail
```

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM
```

The response should have 201 Created HTTP code. During this request MCS automatically created a new version for this representation. You can reach it under the URL that you can find in the location field of the response header - e.g. `http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/versions/408f3ee0-bcf0-11e4-919c-525400ea6731`.

Subsequent versions of the representation might be created to represent in example the progress of work on the data record. Versions might be persistent or temporary. Persistent versions can't be deleted. 

* * *


######Creating representations using Java API

Let's insert our data into eCloud. We have to different files that we want to send to eCloud. Each of them will be stored in a different representation of the same record.

Both the `RecordServiceClient` and the `FileServiceClient` must first be initialized. 

```java
RecordServiceClient recordClient = new RecordServiceClient("http://ecloud.example.com/mcs", "user", "password");
```
```java
FileServiceClient fileClient = new FileServiceClient("http://ecloud.example.com/mcs", "user", "password");
```

It is assumed the appriopriate `Provider` and a `CloudId` are already inserted in the system, as shown in the previous section.

```java
URI edmUri = recordClient.createRepresentation("9H9WXX872WL", "EMD", "exampleProvider");

URI tiffUri = recordClient.createRepresentation("9H9WXX872WL", "TIFF", "exampleProvider");

URI thumbUri = recordClient.createRepresentation("9H9WXX872WL", "thumbnail", "exampleProvider");

```

On every call of `createRepresentation()` a new `Representation` is created (the old ones still remain alive). The representation can be accessed by the URI returned. 

For example:
```java
System.out.println(edmUri);
```

will return:
```java
http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/versions/b17c4f60-70d0-11e4-8fe1-00163eefc9c8
```


Entering the URI in a browser will return the representation:
```xml
<representation>
  <allVersionsUri>http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/versions</allVersionsUri>
  <cloudId>9H9WXX872WL</cloudId>
  <creationDate>2014-11-20T17:11:32.193+01:00</creationDate>
  <dataProvider>exampleProvider</dataProvider>
  <persistent>false</persistent>
  <representationName>EDM</representationName>
  <uri>http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/versions/b17c4f60-70d0-11e4-8fe1-00163eefc9c8</uri>
  <version>b17c4f60-70d0-11e4-8fe1-00163eefc9c8</version>
</representation>
```

Subsequent versions of the representation might be created to represent in example the progress of work on the data record. Versions might be persistent or temporary. Persistent versions can't be deleted. 

* * *

### Adding files to representations 

You just created metadata entries for your data record representation. Now you can attach real data to them. You have to choose a version you want to add file to. 

***

######Adding files to representation using REST API

Send a POST request:

Insert a thumbnail:
```bash
curl -X POST --user user:password -H "Content-Type: multipart/form-data" -F "mimeType=application/png" -F "data=@thumbail.png" http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/files
```
An EDM xml file:
```bash
curl -X POST --user user:password -H "Content-Type: multipart/form-data" -F "mimeType=application/xml" -F "data=@EDM.png" http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/versions/3xw23f0-bcf5-1e3-919c-5254sdsaq31/files
```

A TIFF image:
```bash
curl -X POST --user user:password -H "Content-Type: multipart/form-data" -F "mimeType=application/tif" -F "data=@img.tif" http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/TIFF/versions/32233f0-bc333-1e3-919c-52dfgdfdf1/files
```

URI to the created files will be in location field of the response header.

You can add multiple files to a representation.

***


######Adding files to representation using Java API

```java
String myXml = "<myxml><someElement /></myxml>";
        
byte[] bytes = myXml.getBytes("UTF-8");
InputStream contentStream = new ByteArrayInputStream(bytes);
String mediaType = "text/xml";

URI myXmlUri = fileClient.uploadFile(cloudId.getId(), "edm", "b17c4f60-70d0-11e4-8fe1-00163eefc9c8", contentStream, mediaType);
```

On every call of `uploadFile()` a URI is returned that provides access to the uploaded content.

For example:
```java
System.out.println(myXmlUri);
```

will return 
```java
http://ecloud.eanadev.org:8080/ecloud-service-mcs-rest-0.3-SNAPSHOT/records/L9WSPSMVQ85/representations/edm/versions/b17c4f60-70d0-11e4-8fe1-00163eefc9c8/files/ef9322a1-5416-4109-a727-2bdfecbf352d
```

However, accessing this URI from your browser is NOT possible, as the uploaded content is by default locked and not accessible to the public. 


* Accessing the uploaded File  *

Accessing the uploaded content is possible by using the `FileServiceClient` with the same username + password used to create the content. For example:

```java
InputStream myInputStream = fileClient.getFile(cloudId.getId(), "edm", "b17c4f60-70d0-11e4-8fe1-00163eefc9c8", "ef9322a1-5416-4109-a727-2bdfecbf352d");
```

***

### Creating versions
Versions in eCloud were introduced to model the progress of work on a data record. 

***
###### Creating versions using REST API

If you want to create the next version of your EDM representation send a request:

```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider' http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/EDM/
```

The URL to the newly created version will be in request header (in location field). You can add some files as we did before.

***
###### Creating versions using JAVA API

Java Client to create a new representation version uses `createRepresentation` method. In order to create one another version you just have to again call (specifing cloudId, representationName, providerId):

```java
URI newVersion = recordClient.createRepresentation("9H9WXX872WL", "EMD", "exampleProvider");
```

Returned URI will point on the newly created version.


### Persisting versions
The newly created version is a temporary one. If the version is persistent it cannot be removed. Let's make one of our representation versions a persistent one. 

***

##### Persisting versions using REST API
Send a POST request

```bash
curl -X POST --user user:password  http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/TIFF/versions/32233f0-bc333-1e3-919c-52dfgdfdf1/persist
```

In response you should get a 201 code.

*** 

##### Persisting versions using JAVA API
Use `RecordServiceClient#persistRepresentation` method and specify cloudId, representationName and versionId:
```java
recordClient.persistRepresentation("9H9WXX872WL", "TIFF", "32233f0-bc333-1e3-919c-52dfgdfdf1");
```

## Deleting data
### Deleting versions

***
##### Deleting versions using REST API
Send a DELETE request:

```bash
curl -X DELETE --user user:password
http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/
```

***
##### Deleting versions using JAVA API

Use `deleteRepresentation` method of `RecordServiceClient` class, specifying cloudId, representationName and versionId:
```java
recordClient.deleteRepresentation("9H9WXX872WL", "thumbnail", "6ab713f0-bcf5-11e4-919c-525400ea6731");
```
***
You can only delete a temporary version of a representation. If you will try to remove a persistent version you will get a 405 Method Not Allowed error (`CannotModifyPersistentRepresentationException` in Java).
Deleting representations with all its versions is only possible for users with admin permissions.

#Creating datasets

***
#####Creating datasets using REST API
You can organize your provider records into logical sets called datasets. To create one send a request:
```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'dataSetId=exampleDataSet' http://ecloud.examlpe.com/mcs/data-providers/exampleProvider/data-sets
```
You have to send dataSetId of your choice in the form.

##Assigning versions to datasets
***
#####Assigning versions to datasets using REST API
Now you can assign your records to this dataset. Send a request to `assignments` resource providing cloudId, representation name and version identifier in a form.

```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'cloudId=9H9WXX872WL&representationName=thumbnail&version=6ab713f0-bcf5-11e4-919c-525400ea6731' -i http://ecloud.example.com/mcs/data-providers/exampleProvider/data-sets/exampleDataSet/assignments
```

***
#####Assigning versions to datasets using JAVA API
`DataSetServiceClient` must be initialized first.
```java
DataSetServiceClient datasetClient = new DataSetServiceClient("http://ecloud.example.com/mcs", "user", "password");
```
Now you can assign your records to this dataset. Use `DataSetServiceClient#assignRepresentationToDataSet` method providing cloudId, dataSet id, providerId, representation name and version identifier as parameters.

```java
datasetClient.assignRepresentationToDataSet("exampleProvider", "exampleDataSet", "9H9WXX872WL","thumbnail","6ab713f0-bcf5-11e4-919c-525400ea6731")
```
***

##Viewing dataset contents
***
##Viewing dataset contents using REST API
```bash
curl -X GET  -H "Accept: application/json" --user user:password -i  http://ecloud.example.com/mcs/data-providers/exampleProvider/data-sets/exampleDataSet/
```

***
##Viewing dataset contents using REST API
Provide provider id and data set id.
```java
List<Representation> representations = datasetClient.getDataSetRepresentations("exampleProvider", "exampleDataSet");
```
***

##Removing the assignment
***
#####Removing the assignment using REST API
To remove the connection between representation version and dataset send POST request
```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'cloudId=9H9WXX872WL&representationName=thumbnail&version=6ab713f0-bcf5-11e4-919c-525400ea6731' -i http://ecloud.example.com/mcs/data-providers/exampleProvider/data-sets/exampleDataSet/assignments
```

***
#####Removing the assignment using REST API
To remove the connection between representation version and dataset use `DataSetServiceClient#unassignRepresentationFromDataSet` method. Provide: providerId, dataSetId, cloudId, representationName:

```java
datasetClient.unassignRepresentationFromDataSet("exampleProvider", "exampleDataSet","thumbnail","version=6ab713f0-bcf5-11e4-919c-525400ea6731");
```

#Permissions

**_Please note that in current version of eCloud access is limited on a level of version files. That means that version metadata is available for everybody to read. Only the content of the file is not public but it can be changed using the request above._**

**_This is going to change in the new release when permissions will be set on versions level._**

***
#####Playing with permissions using REST API
Let's assume that you want to make your thumbnail files publicly available. In order to do so you have to change permissions for `thumbnail` representations of your records.

```bash
curl -X POST --user user:password -i http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/permit
```

If you want to give permissions to another eCloud user use:
```bash
curl -X POST --user user:password http://ecloud.example.com/mcs/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/users/anotherUser/permit/permission
```

***
#####Playing with permissions using JAVA API
NOT IMPLEMENTED YET!