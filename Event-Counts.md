Event count provides number of events in a given duration with applied conditions.

## Request
    {
        "opcode": "count",         // This is count operation (not-null)
        "table": "test-app",       // Your app/tablename (not-null)
        "filters": [               // Array of filters (default: no filters)
           {
               "field": "battery",
               "operator": "greater_than",
               "value": 48
           }
        ],
        "field": "os_version",   // Count will be calculated for those docs where this particular field is not-null (Optional - leave this field null to get count of all docs)
       "distinct": false
    }

If field is set and distinct is true, then result will be count of distinct values of that particular field.

## Response
    {
       "opcode": "count",
       "count": 12
    }