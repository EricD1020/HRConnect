# Set discontent  
  
  
setProperty(setProperty(json('{}'), '$content-type', if(equals(outputs('ext'), 'pdf'), 'application/pdf', if(equals(outputs('ext'), 'png'), 'image/png', 'image/jpeg'))), '$content', triggerBody()?['file']?['contentBytes'])  
