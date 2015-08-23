# *Developer Tutorial v0.3*

<img src="http://pro.europeana.eu/files/Images/Footer_logos/eCloud_logo_footer%20%284%29.png" align="right"  width="200">



<!-- toc -->

* [Introduction](#introduction)
* [Data Model](#data-model)
* [Using the API](#using-the-api)
* [Data Providers](#data-providers)
  * [Creation](#creation)
* [Identifiers](#identifiers)
  * [Creation](#creation)
  * [Listing](#listing)
* [Records, Representations and Files](#records-representations-and-files)
  * [Representations](#representations)
  * [Files and Versions](#files-and-versions)
  * [Deletion](#deletion)
* [Datasets](#datasets)
  * [Creation](#creation)
  * [Modification](#modification)
  * [Listing](#listing)
  * [Deletion](#deletion)
* [Permissions](#permissions)
  * [Permission Granularity](#permission-granularity)
  * [Using Permissions](#using-permissions)
* [Future Work and Contact](#future-work-and-contact)

<!-- toc stop -->


# Introduction

Europeana Cloud is Europeana’s new cloud-based infrastructure for storing and sharing cultural heritage data. The goal of this tutorial is to introduce its Developer API. 

The data stored by Europeana Cloud  is structured according to the Europeana Cloud Data Model (NOTE:  Please be aware that Europeana Cloud Data Model is different than the Europeana Data Model (EDM). Differences between these models are presented later on in this tutorial). The API of Europeana Cloud consists of standard REST services over HTTP which allow structuring data according to the data model and storing it in the system. To use the API, it is essential first to understand the data model, the subject of the next section.

# Data Model

The goal of Europeana Cloud is to allow storing, sharing and processing data of various types. The data model was designed to capture relationships between various pieces of data which support data aggregation workflows. Several types of entities make up the data model.
 

<a href="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_0.png"><img src="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_0.png" width="600"></a>

Digital objects and metadata records, most common types of cultural heritage data, are stored in physical files. Often several files represent the same object, for example a master file of a scanned artwork and a metadata record of this artwork. We call these different ways to represent a cultural heritage object *representations*. In the last example we’ll then have two representations: one for the scan and one for the metadata record. It is possible that one representation will contain several physical files, for example when a newspaper scan is spread over several files, one for each page.

As a whole, a representation, can change over time. For example, a metadata record can be edited or a scan can be replaced with a better one. To reflect these changes, representations have *versions*. That is, more than one version of a representation can exist and consecutive versions of a representation correspond to its consecutive changes. Versions will always be numbered. We will usually look at the most recent version but we’ll sometimes want to keep the old ones, e.g.  for provenance needs, or when it is already in use by someone.

Altogether, various representations of the same object form a *record*. Hence, a record is a collection of all available representations of a cultural object upon its various versions and files. 

Finally records can be grouped for various reasons. These groups of records are call *datasets*. A single record can belong to multiple datasets.

This data model can look complicated, but it really is not. We’d like to demonstrate it with a simple example from real life. 

Consider, for example, a data provider who has a metadata record about a painting in an XML file, a scan of the painting in a TIFF file and a preview version of the scan in a JPG file. To store this data in Europeana Cloud the data provider could create a record consisting of three representations conveniently named after the file types - XML, TIFF and JPG. But such an approach may be misleading if for some reason both the full and preview version of the image will be in JPG format or if XML format will be also used to store metadata in another schema. Therefore the suggestion is to avoid representation names limited to the technical file format and use more meaningful names e.g. "master", “preview”, “EDM”, “METS” etc. especially that the information about technical file formats can be retrieved from Europeana Cloud as technical metadata associated with versions (NOTE:  It is also planned to develop guidelines regarding the shared representations naming to facilitate the reuse of representations in the aggregation workflow. This development will be part of the process of migration of Europeana data to Europeana Cloud storage services.). Each representation will have one file and the entire structure will look like this:

<a href="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_1.png"><img src="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_1.png" width="400"></a>

Our data provider can decide that to one of the representations a new file needs to be added:

<a href="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_2.png"><img src="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_2.png" width="400"></a>

One day a better scan of the painting arrives and another version is added to the TIFF representation:

<a href="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_3.png"><img src="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_3.png" width="400"></a>

Finally, our data provider can add more records to the system and divide them into two groups. For this two datasets are created and individual records are assigned to these datasets:

<a href="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_4.png"><img src="https://raw.githubusercontent.com/europeana/Europeana-Cloud/f79a40fba235ff4397556e2a2553d22c1dba0f1d/etc/tutorial/images/image_4.png" width="600"></a>

Finally, it is important to mention the relation between the described data model and [EDM](http://pro.europeana.eu/page/edm-documentation), Europeana Data Model. EDM is a high-level conceptual model for describing cultural heritage objects. As you just saw, the Europeana Cloud Data Model is a low-level model for storage and aggregation purposes. The models serve different needs and are easily compatible. Europeana Cloud Data Model can store EDM representations in parallel to representations in other formats. In the future we can also consider working out some relationships between the two but at the moment they are not related.

# Using the API

Here are some technical essentials to start using the API:

* The base URL for the API is [cloud.europeana.eu/api](http://cloud.europeana.eu/api)

* To use the API one needs a user. Obtain one from the Europeana Cloud team.

* The part of the Tutorial below gives examples and demonstrates demonstrates the API calls using the popular command line utility cURL for submitting HTTP requests.  One can use other tools to submit HTTP requests if desired.

* In the future we'll also provide convenient client-side libraries in popular languages, such as Java. 

* In the examples below user credentials are provided using the *--user* parameter

# Data Providers

Each piece of data uploaded to Europeana Cloud is to be owned by a data provider. You can manage the data providers - create or update them - using the API. Let's start with creating one. This is done using the [/data-providers](https://loheria.man.poznan.pl/docs/uis/#-962478344) method. 

## Creation

You need to provide an unique identifier for the provider in the providerId parameter. You can specify additional properties and send them as JSON in data block:

```bash
curl -X POST -H "Content-Type: application/json" --user user:password -d '{
    "organisationWebsiteURL": "example.com",
    "officialAddress" : "address@example.com",
    "digitalLibraryURL" : "example.com/library",
    "organisationName": "Example",
    "remarks": "example remarks",
    "contactPerson": "John example"
}' -i https://cloud.europeana.eu/api/data-providers?providerId=exampleProvider
```

If the provider was created successfully you will get a response with HTTP code 200. You can use the GET method on the same endpoint to  make sure that the system returns information about the data provider, when queried by its id:

```bash
curl -X GET  -H "Accept: application/json" --user user:password -i https://cloud.europeana.eu/api/data-providers/exampleProvider
```

The response should look like this:

```json
{
    "id":"exampleProvider",
    "partitionKey":-1322970774,
    "properties":
    {
        "contactPerson":"John example",
        "digitalLibraryURL":"example.com/library",
        "officialAddress":"address@example.com",
        "organisationName":"Example",
        "organisationWebsiteURL":"example.com",
        "remarks":"example remarks"
    }
}
```

# Identifiers

## Creation

Every record has a unique identifier in Europeana Cloud. We call these identifiers "global". A record can also have an identifier in its original the system; these ïdentifiers are referred to as “local”. 

Prior to uploading data to a record, the system needs to generate its global identifier and map it to the local one.

```bash
curl -X POST --user user:password -i https://cloud.europeana.eu/api/cloudIds?providerId=exampleProvider\&recordId=exampleLocalRecord
```

The response will contain the mapping between the local record and the newly created identifier LE27IU4ZYQP4OQU2EJLCT2LSSDZO2YVIJYX27JWT4RN7PQNF76IA:

```bash
{   
   "id": "LE27IU4ZYQP4OQU2EJLCT2LSSDZO2YVIJYX27JWT4RN7PQNF76IA",
   "localId": {
      "providerId": "exampleProvider",
      "recordId": "exampleLocalRecord"
   }
}
```

You can also choose not to provide a local identifier if it will not be used

```bash
curl -X POST --user user:password https://cloud.europeana.eu/api/cloudIds?providerId=exampleProvider
```

The newly created global identifier and a local one can be found in the response:

```bash
 { 
"id": "NFKFJROBL4B7V6VGBE4LBTHPRLXSKLCBLCZYAEHCLA7VZ3FWAKJQ",
   "localId": {
      "providerId": "exampleProvider",
      "recordId": "TYAGJAWWDALPUXUUTTXBSZ26VSZRMWJ5RBOFK5KOGOBT35AN5HOQ"
   }
}
```

## Listing

You can browse all the global ids associated with a specific data provider using the [/cloudIds](https://loheria.man.poznan.pl/docs/uis/#1901156107) REST endpoint: 

```bash
curl -X GET  -H "Accept: application/json" --user user:password -i https://cloud.europeana.eu/api/data-providers/exampleProvider/cloudIds
```

In the response we should get a list of all cloud identifiers assigned to our provider.

```bash
{

  "results": [

   {

     "type": "cloudId",

     "id": "NFKFJROBL4B7V6VGBE4LBTHPRLXSKLCBLCZYAEHCLA7VZ3FWAKJQ",

     "localId": {

       "providerId": "exampleProvider",

       "recordId": "TYAGJAWWDALPUXUUTTXBSZ26VSZRMWJ5RBOFK5KOGOBT35AN5HOQ"

     }

   },

   {

     "type": "cloudId",

     "id": "LE27IU4ZYQP4OQU2EJLCT2LSSDZO2YVIJYX27JWT4RN7PQNF76IA",

     "localId": {

       "providerId": "exampleProvider",

       "recordId": "exampleLocalRecord"

     }

   }

 ]

}
```

Now you are ready to fill Europeana Cloud with some data.

# Records, Representations and Files

A record is the central entity of the storage system. It has a global identifier and and consists of several representations. 

## Representations

Lets get back to our example in the Data Model section. Say that you want to create a record out of the three files you have. Each one will be stored in a different representation. Creating new representations is done using the [/records](https://loheria.man.poznan.pl/docs/mcs/#-1566816021) REST endpoint:

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/TIFF
```

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail
```

```bash
curl -X POST "Accept: application/json" --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'providerId=exampleProvider'  https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/EDM
```

When successful, the response will have HTTP status code 201 (Created). Note that when a new representation is created, it is automatically assigned a new version. This new version can be reached directly using a URL which is returned in the *location* field of the response header. The URL will be of the following format:

```bash
https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731
```

Subsequent versions of a representation can be created further in the future, for example to reflect ongoing work on a file. 

## Files and Versions

You just created metadata entries for your data representations. Now it’s time to attach real data to them. For this the [/versions](https://loheria.man.poznan.pl/docs/mcs/#-1735591924) REST endpoint is used. For example, to add a thumbnail file to a previously created representation *thumbnail*:

```bash
curl -X POST --user user:password -H "Content-Type: multipart/form-data" -F "mimeType=application/png" -F "data=@thumbnail.png" https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/files
```

URI of the newly added file will be returned in the *location* field of the response header:

```bash
https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/files/141bf166-532d-4ebb-8a41-c4db22ed4925 
```

You can add multiple files to a version.

The newly created version is a temporary one, which means it can be removed. To make a version persistent, you can use the /persist call:

```bash
curl -X POST --user user:password  https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/TIFF/versions/32233f0-bc333-1e3-919c-52dfgdfdf1/persist
```

A successful call will return 201 HTTP Code.

## Deletion

Versions can be deleted using the DELETE call as follows:

```bash
curl -X DELETE --user user:password
https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/
```

You can only delete a temporary version of a representation. If you will try to remove a 

persistent version you will get HTTP status code 405 (Not Allowed).

# Datasets

Datasets in Europeana Cloud are a way to group records for thematic or operational reasons. One record can belong to many datasets.

## Creation

To create a new dataset, use the [/dataset](https://loheria.man.poznan.pl/docs/mcs/#-278753804) call where you specify the name of the dataset.

```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'dataSetId=exampleDataSet' https://cloud.europeana.eu/api/data-providers/exampleProvider/data-sets
```

## Modification

Having created one, you can assign your representation versions to this dataset. To do this use the [/assignments](https://loheria.man.poznan.pl/docs/mcs/#1914399726) call providing the global id, the representation name and the version identifier. If you won't pass the version identifier parameter, the latest persistent version will be assigned to data set.


```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'cloudId=9H9WXX872WL&representationName=thumbnail&version=6ab713f0-bcf5-11e4-919c-525400ea6731' -i https://cloud.europeana.eu/api/data-providers/exampleProvider/data-sets/exampleDataSet/assignments
```

To remove a representation version from a dataset, use the /assignments REST method when you specify the dataset and representation URL:

```bash
curl -X POST --user user:password -H "Content-Type: application/x-www-form-urlencoded" -d 'cloudId=9H9WXX872WL&representationName=thumbnail&version=6ab713f0-bcf5-11e4-919c-525400ea6731' -i https://cloud.europeana.eu/api/data-providers/exampleProvider/data-sets/exampleDataSet/assignments
```

## Listing

To view the content of a dataset, use the /data-sets REST endpoint when providing the data provider id and the dataset id.

```bash
curl -X GET  -H "Accept: application/json" --user user:password -i  https://cloud.europeana.eu/api/data-providers/exampleProvider/data-sets/exampleDataSet/
```

## Deletion

To delete the dataset use the /data-sets REST endpoint when providing the data provider id and the dataset id.

```bash
curl -X DELETE -H "Accept: application/json" --user user:password -i  https://cloud.europeana.eu/api/data-providers/exampleProvider/data-sets/exampleDataSet/
```

# Permissions

## Permission Granularity

In Europeana Cloud access to data entities is governed by permissions assigned to these entities. The way these permissions represent our policies on access and rights will be based on the general principles listed in the Europeana Cloud Access Framework.

In the current version access is managed on the level of files. That means that data owners can grant or revoke access to files owned by them. In future versions we will consider extending permission management also to higher levels: representations, records or datasets.

## Using Permissions

Taking our example, assume that you want to make your thumbnail files publicly available. For this use the /permit REST call to to change permissions for thumbnail representations of your records.

```bash
curl -X POST --user user:password -i https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/permit
```

If you want to give permissions to another user user:

```bash
curl -X POST --user user:password https://cloud.europeana.eu/api/records/9H9WXX872WL/representations/thumbnail/versions/6ab713f0-bcf5-11e4-919c-525400ea6731/users/anotherUser/permit/permission
```

# Future Work and Contact

Europeana Cloud is now in its alpha phase. During the remainder of the project we’ll improve the platform and the API based on the feedback from the community. 

We welcome your feedback. Please write to pavel.kats at europeana.eu.

# Reference
Here are the links to REST API documentation:

https://felicia.man.poznan.pl/docs/v0.3/uis/

https://felicia.man.poznan.pl/docs/v0.3/mcs/

https://felicia.man.poznan.pl/docs/v0.3/dls/

https://felicia.man.poznan.pl/docs/v0.3/dps/

https://felicia.man.poznan.pl/docs/v0.3/aas/