This extension can be called to move and clean-up orphaned items using a specified trash folder and state. 

Items moved to the specified folder will be forced into the specified trash state if in some other state, using a comma separated list of transitions to attempt. Items in the trash state will be purged after an optionally-specified number of days. This includes items not in or previously moved to the trash folder. 

Orphaned items will be moved into the trash folder. Folder structure //Folders/{trash folder name}/{community name} will be used to split up items by folder. Orphaned items will be placed into a folder based upon the date they were found //Folders/{trash folder name}/{community name}/Orphaned-20101112 sys_title of orphaned items will be appended with (1) (2) etc. if there are duplicates. If more than 200 orphaned items are found for the community subfolders 1-200,201-400 etc. will be created. 

Orphaned items will be forced into trash state when being moved. Empty trash folders below the top level community folder will be removed after processing. A separate view can be made to show items with AA relationships to items in trash state so they can be manually cleaned up before automatic removal. 

This code uses some api calls that should not be used in normal applications - these have been used to bypass regular process steps and validation code to force adding of items to folders, and transitions that may have failed through regular mechanisms. 