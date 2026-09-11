# 3 filter array  
  
|Filter array name  |From                                 |Condition expression                                                                  |  
|-------------------|-------------------------------------|--------------------------------------------------------------------------------------|  
|`filterCurrentOk`  |`body('Parse_JSON')?['criteria']`    |`or(equals(item()?['status'], 'Met'), equals(item()?['status'], 'Not Applicable'))`   |  
  
  
|`filterCurrentGap` |`body('Parse_JSON')?['criteria']`    |`or(equals(item()?['status'], 'Partially Met'), equals(item()?['status'], 'Not Met'))`|  
  
  
|`filterPreviousGap`|`body('Parse_Previous')?['criteria']`|same as `filterCurrentGap`                                                            |  
