### PSOThumbnailGenerator
Automatically generates a thumbnail for an uploaded image.

### Initialization Parameters
**compression**: Default value: 0.85  
**stepFactor**: Default value:  2  
**imageFormat**: Default value: jpeg  
**maxInterpolationSize**: Default value: 1000000  

### Extension Parameters
**Name**: SourceFieldName  
**Type**: java.lang.String  
**Description**: The name of the field that contains the image to thumbnail.    
***
**Name**: ThumbnailFieldName  
**Type**: java.lang.String  
**Description**: The name of the field that the thumbnail should be saved to.  
***
**Name**: MaxDimension  
**Type**: java.lang.String  
**Description**: Max dimension must be specified unless width or height is specified  
***
**Name**: Thumbnail_prefix  
**Type**: java.lang.String  
**Description**: The prefix if any to pre-pend to the thumbnail image filename.  
***		
**Name**: Thumbnail_Width  
**Type**: java.lang.String  
**Description**: Specified width for thumbnail (optional)  
***
**Name**: Thumbnail_Height  
**Type**: java.lang.String  
**Description**: Specified height for thumbnail (optional)  
***
**Name**: UseOriginalFileFormat  
**Type**: java.lang.String  
**Description**: Use original file format if "yes". Otherwise JPG will be used.  
