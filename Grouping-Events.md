The _group_ operation is mean to derive multi-level group-by aggregation on events. This is assuming your events have proper fields that lend themselves to the aggregation operation. This operation also accepts filters to narrow down the search query.

The following example shows a group by query that shows distribution of all app load events across OS types and version breakup therein.

##Request

    {
        "opcode": "group",    //This is group operation (not-null)
        "table": "test-app",  //Your app name
        "filters": [         //Array of filters (default: no filters)
            {
               "field" : "header.eventType",
               "operator" : "equals",
               "value" : "APP_LOAD"
            }
        ],
        "nesting": [
            "os",            //Top level: group events by type of device OS
            "version"        //Next level: os version distribution
        ]
    }

##Response
    {
        "opcode": "group",
        "result": {
            "android": {
                "3.2": 2019,
                "4.3": 299430,
                "4.4": 100000032023
            },
            "ios": {
                "6": 12281,
                "7": 23383773637
            }
        }
    }

For complete list of applicable filters, refer [Filters](Filters).