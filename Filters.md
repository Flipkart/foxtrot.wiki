Following filters are currently provided.

**Between** : This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "between",
        "from" : <start_value>,
        "to" : <end_value>
    }

**Greater than Equals** : This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "greater_equal",
        "value" : <start_value> (including it)
    }

**Greater Than** : This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "greater_than",
        "value" : <start_value> (excluding it)
    }

**Less than Equals** : This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "less_equal",
        "value" : <end_value> (including it)
    }

**Less Than** This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "less_than",
        "value" : <end_value> (excluding it)
    }

**Less Than** : This filter is applicable for numeric data types. Filter structure -
    
    {
        "field" : <field_name>,
        "operator" : "less_than",
        "value" : <end_value> (excluding it)
    }

**Equals** : This filter is applicable for all datatypes. Filter structure - 

    {
        "field" : <field_name>,
        "operator" : "equals",
        "value" : <value to be compared>
    }

**Not Equals** : This filter is applicable for all datatypes. Filter structure - 

    {
        "field" : <field_name>,
        "operator" : "not_equals",
        "value" : <value to be compared>
    }

**Contains** : This filter is applicable for string datatype. Filter structure -

    {
        "field" : <field_name>,
        "operator" : "contains",
        "value" : <substring to look for>
    }