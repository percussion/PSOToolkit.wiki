### Overview
A field input transform for copying one field to another.
This is an extended version of the stock sys_copyParameter extension that allows conditional copy.  This way you can copy an uploaded filename to one used in the location field only if one has not been manually entered.  This can also concatenate the value if it is too large for fields where the destination is smaller than the source.

### Initialization Parameters
None. 

### Extension Parameters
**Name**: source  
**Type**: java.lang.String  
**Description**: The request parameter name to be copied    
***
**Name**: destination  
**Type**: java.lang.String  
**Description**: The request parameter name to receive copy.  
***
**Name**: onlyIfEmpty  
**Type**: java.lang.String  
**Description**: Optional. Do not populate if value already specified. Default false, turn on with "true"  
***
**Name**: fieldSize  
**Type**: java.lang.String  
**Description**: Optional. Truncate copied value to this number of characters.  
***		
**Name**: cleanup  
**Type**: java.lang.String  
**Description**: Optional cleanup filename. Turn on with "true".  Will strip/replace invalid filename characters from the value to make it suitable for a filename.   
***
**Name**: includesExtension  
**Type**: java.lang.String  
**Description**: Optional.  Keep a final . for an extension.  Turn on with "true"  
***
**Name**: forceLower  
**Type**: java.lang.String  
**Description**: Optional.  Force to lower case.  turn on with "true".
***
**Name**: doNotCopyEmpty  
**Type**: java.lang.String  
**Description**: Optional.  Do not blank destination if source is blank.  Turn on with "true".
***
**Name**: stripExtension  
**Type**: java.lang.String  
**Description**: Optional.  Do we strip any extension if exists. Turn on with "true".
***
**Name**: prefix  
**Type**: java.lang.String  
**Description**: Optional. Prefix to add to filename.
***
**Name**: suffix  
**Type**: java.lang.String  
**Description**: Optional. Suffix to add to filename before and extension.
***
**Name**: forceExtension  
**Type**: java.lang.String  
**Description**: Optional. add or replace extension with this value, do not include '.'

