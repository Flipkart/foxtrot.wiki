Table management APIs are used to create and manage metadata about a table.

##Creating a table
To create a table the create table API needs to be used.

**Endpoint:** /foxtrot/v1/tables

**HTTP Method:** POST

**Content-type:** application/json

**Returns:** HTTP 201/Created on success

###Request
    {
        "name": "test",     //Name of the table (not-null)
        "ttl" : 7         //Number of days for which table data will be kept (unused, in range [1-60])
    }

##Get table information
To get table meta use the table get API.

**Endpoint:** /foxtrot/v1/tables/{table}

**HTTP Method:** GET

**Content-type:** application/json

**Returns:** HTTP 200/OK with the table information in the body.

##List all tables
To get a list of tables in foxtrot use the table list API.

**Endpoint:** /foxtrot/v1/tables

**HTTP Method:** GET

**Content-type:** application/json

**Returns:** HTTP 200/OK with a list of table information in the body.

##Table field metadata
Foxtrot can extract and forward the field metadata from the events you send. The list of fields and their types can be received by using the field meta API. The list returned is a super-set of all the different fields present across all events for that table.

**Endpoint:** /foxtrot/v1/tables/{table}/fields

**HTTP Method:** GET

**Content-type:** application/json

**Returns:** HTTP 200/OK with response in the following format.

###Field meta response

    {
        "table": "foxtest",
        "mappings": [
            {
                "field": "data.component",
                "type": "STRING"
            },
            {
                "field": "header.appName",
                "type": "STRING"
            },
            ...
    }
