# Final json  
  
setProperty(  
  setProperty(body('Parse_JSON'), 'overallStatus', outputs('overallStatus')),  
  'progress',  
  if(empty(<PreviousReviewJson>), json('{}'), outputs('progress')))  
