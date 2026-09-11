# Filter array critical gaps  
  
Left:  
and(equals(item()?['severity'], 'Critical'), not(equals(item()?['status'], 'Met')), not(equals(item()?['status'], 'Not Applicable')))  
  
  
Compose action after:  
if(equals(body('Parse_JSON')?['overallStatus'], 'Not a form'), 'Not a form',  
  if(or(equals(body('Parse_JSON')?['formTypeMismatch'], true), greater(length(body('criticalGaps')), 0)),  
    'Needs Revision', 'Ready'))  
