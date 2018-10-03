Console APIs are used to create, update and delete consoles.

## Creating a console

To create a console, create console API is used

**_Endpoint**:_ /foxtrot/v2/consoles

**_HTTP Method_**: POST

**_Content-type_** application/json

**_Returns_**: HTTP 201/Created on success

**_Parameters_**:

_**name**_ (Required) - Name of the console

_**sections**_ - list of console sections

### **Request**
```json
{
  "id": "console-test",
  "name": "Console-Test",
  "sections": [
    {
      "id": "",
      "name": "",
      "tileList": [
        "76ea9952-647d-4b8b-bc8a-4ed6e40352c7"
      ],
      "tileData": {
        "76ea9952-647d-4b8b-bc8a-4ed6e40352c7": {
          "id": "76ea9952-647d-4b8b-bc8a-4ed6e40352c7",
          "title": "Payment",
          "tileContext": {
            "period": "minutes",
            "timeframe": "5",
            "nesting": [
              "eventData.eventType"
            ],
            "uniqueKey": null,
            "ignoreDigits": "0",
            "selectedValue": "",
            "widgetType": "full",
            "table": "payment",
            "chartType": "bar",
            "filters": [],
            "uiFiltersList": [
              "CONFIRMATION_CREATED"
            ],
            "row": 1,
            "isnewRow": true,
            "tabName": "",
            "position": 1,
            "widgetSize": 12
          },
          "children": []
        }
      }
    }
  ]
}
```


## Getting all consoles

To get all console, getAll API is used

**_Endpoint_**: /foxtrot/v2/consoles

**_HTTP Method_**: GET

**_Content-type_**: application/json

**_Returns_**: HTTP 200/OK

### **Response**: 
Returns a list of console objects



## Getting console using id

To get a console using id, get API is used

_Endpoint:_ /foxtrot/v2/consoles/{id}

_HTTP Method_: GET

_Content-type_ application/json

_Returns_: HTTP 200/OK

### Response : 
Returns the console object


## Delete a console

To delete a console using id, delete API is used

_Endpoint:_ /foxtrot/v2/consoles/{id}

_HTTP Method_: DELETE

_Content-type_ application/json

_Returns_: HTTP 200/OK



