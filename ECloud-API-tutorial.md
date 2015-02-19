This guide will show you how to use Europeana Cloud API to perform some basic operations.

**To start with this tutorial you have to have an user account. Please ask eCloud admin to create one for you.**

1. Creating data provider 
Only data providers can upload data to eCloud. Let's start with creating one:

### HTTP API
```bash
curl -X POST -H "Content-Type: application/json" --user user:password -d '{
    "organisationWebsiteURL": "example.com",
    "officialAddress" : "address@example.com",
    "digitalLibraryURL" : "example.com/library",
    "organisationName": "Example",
    "remarks": "example remarks",
    "contactPerson": "John example"
}' -i http://example.com/ecoud/uis/data-providers?providerId=exampleProvider
```
You should get a response with 200 HTTP code (created).

Now we can check how our provider looks like in eCloud.

```bash
curl -X GET  -H "Accept: application/json" --user admin:admin -i http://example.com/ecloud/uis/data-providers/exampleProvider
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


### JAVA API
TODO