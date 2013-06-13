### Overview
This FolderContent Relationship effect is designed to auto generate Landing Pages for NavOns when they are created for the first time.  This is useful in sites that make use of Managed Navigation as it eliminates a task that must be performed for every Folder and NavOn added to the sites Navigation.  The current version assumes one landing page type per system.  The extension may be enhanced in the future to support multiple landing page types/site configurations. 

### Status 
This extension is currently in Development / Testing status

### Usage
To enable the effect, open the Workbench and go to the System View.  Expand Relationship Types->System and select the FolderContent relationship, opening it's properties.  On the Effects tab, add a new Effect, with an Execution Context of Pre-Construction, and a Direction of Either.  

Select the PSNavLandingPageGeneratorEffect from the drop-down and enter the appropriate values for each parameter following the Parameter documentation below. Save the FolderContent relationship type. 

Login to Context Explorer and create a new Folder in a Site that has Managed Navigation enabled. A NavOn and  a Landing Page should be created.

## Troubleshooting
To enabled debug logging for the Effect to troubleshoot configuration or installation problems, add the following snippet to your /AppServer/server/rx/conf/log4j.xml file, and save the file. 

``  <logger name="com.percussion.pso.effects.PSNavLandingPageGeneratorEffect">``  
``      <level value="DEBUG" />``   
``   </logger>``  
 
Extended debug output will be output to the server.log at the next server Polling interval.  Debug logging is quite verbose, so be sure to set the log level to INFO once troubleshooting is completed or in Production environments. 

### Init Parameters
None

### Extension Parameters
**Name**: navon.landingpage.default.ct  
**Type**: java.lang.String  
**Description**: Specifies the Content Type name to use for the Landing Page content items. The content type name must exist and must be available to all communities on the system.    
***
**Name**: navon.landingpage.default.title.template  
**Type**: java.lang.String  
**Description**: Specifies the Landing Page sy_title format.  Defaults to: ``{0}-LP``    
***
**Name**: navon.landingpage.default.displaytitle.field  
**Type**: java.lang.String  
**Description**: Specifies the name of the Display Title field.  For example: displaytitle.    
***
**Name**: navon.landingpage.default.displaytitle.format  
**Type**: java.lang.String  
**Description**: Specifies the format of the Display Title contents.  Defaults to ``{0}``.  
***
**Name**: navon.landingpage.default.required.fields.names  
**Type**: java.lang.String  
**Description**: Optional. Specifies a comma separated list of required field names on the Landing Page content type. These fields will be populated with the default values parameter.
***
**Name**: navon.landingpage.default.required.fields.values  
**Type**: java.lang.String  
**Description**: Optional. Required id field.names parameter is set.  Specifies a comma separated list of values to use for each default field in the required field names parameter. These values will be used when creating the Landing Page item.  For example given a fields.name parameter of: ``callout,description,keywords`` the value parameter could be ``Please enter callout, Please enter description, Please enter keywords``
***
**Name**: navon.landingpage.default.communityid  
**Type**: java.lang.String  
**Description**: Optional. Specifies the Community ID of the Community that the Landing Page should be generated in.  Defaults to the Community of the NavOn.  
***