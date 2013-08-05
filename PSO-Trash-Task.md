This extension can be called to find and move orphaned items into a specified trash folder and transition them to a specified workflow state. The typical implementation involves creating a new Scheduled Task via Content Explorer's Admin tab, and specifying pso_cleanupTraskTask as the extension.

#### Parameters:
**moveOrphans** (true/false)   
determines whether orphaned items are moved to the specified trashFolder

**numberOfDays** (integer)  
the number of days to preserve items prior to their purge. Setting this value to -1 will prevent item purge.

**orphanIsError** (true/false)  
determines whether the occurrence of an orphan is treated as an error for notification purposes

**transitionNames** (comma-separated list of TRIGGER names)  
trigger names in the list will be tried sequentially in order to transition the item to the specified trashState

**trashFolder** (folder path)  
the folder for storing moved orphan/trash items.  Must begin with "//Folders/"

**trashState** (workflow state name)  
the name of the target trash state

The conventional set-up involves adding a new state to the appropriate workflows, e.g. "trash," as well as transitions from each of the pre-existing workflow states to this new "trash" state. For each transition so created, a common trigger should be specified (e.g. "MoveToTrash.") This is the trigger parameter entered in the "transitionNames" field shown above. 

Orphaned items will be moved into the trash folder, and placed into a sub-folder thereof, the name of which will be derived from the orphaned item's community and date found, e.g. 

            //Folders/[trash folder name]/[community name]/Orphaned-20101112           

The sys_title of orphaned items will be appended with (1) (2) etc, if there are duplicates. If more than 200 orphaned items are found for a given community and date, subfolders 1-200,201-400 etc, will be created. 

Items moved to the specified folder will be forced into the specified trash workflow state if in some other state, using the comma separated list of triggers to attempt. Items in the trash state will be purged after the specified number of days, where number of days is greater than or equal to zero AND days is not equal to -1. N.b. that this includes _all_ items in the trash state, not only those moved to the trash folder by this extension. Trash folders rendered empty by the purge operation will be removed after processing. 

<!-- 20130805 cleger - we probably need instructions for the following:

A separate view can be made to show items with AA relationships to items in trash state so they can be manually cleaned-up before automatic removal. -->

This code uses API calls that should not be used in normal applications - API calls that have been used in this case to bypass regular processing steps and validation code in order to force adding of items to folders, and to force transitions that may have failed through regular mechanisms. 

The internal Javadoc for this extension is located at 
          
           http://[host]:[port]/Rhythmyx/Docs/Rhythmyx/PSOToolkit/com/percussion/pso/tasks/TrashTask.html