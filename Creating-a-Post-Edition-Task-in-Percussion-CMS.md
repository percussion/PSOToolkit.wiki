# **Creating a New Post-Edition Task**

This article describes how to create a new Post-Edition Task in Percussion CMS.  A Post-Edition Task can be used to trigger an event or series of events at the end of a publishing edition.

To create a custom post-edition task the PSOToolkit must first be built and installed.  To do this, please refer to the README.md at the root of PSOToolkit repository in GitHub.

Once installed, you can use an IDE of your choice to create a custom package/class to integrate into Percussion CMS.

## **Implementation**

To find a current implementation example, refer to the PSExampleEditionTask.java class found in src/com/percussion/editiontasks.

This class `implements` the `IPSEditionTask` interface and needs to implement three methods:

1. The `init()` method can be left empty for simple use cases.
2. The `getType()` method must return an enum type of `PREEDITION`, `POSTEDITION`, or `PREANDPOSTCONDITION`.  For this use case, we will use the POSTEDITION TaskType.  This can be seen in the example class.
3. The `perform()` method is where most implementation begins.  The method is passed in several parameters to indicate various information to the method.

In the example class outlined above, the parameter 'status' is used to get a list of all pages/items published in the edition.  The example then retrieves the protocol and base URL of the site using the `PSSite` object, and then appends the URL of the page to the site name.

Within the `for` loop, various tasks can be performed with each pages' information.  An HTTP client could be used, for example, to send that URL off for indexing, etc. to a third-party vendor or service.

***

Once a Post-Edition Task class has been completed, it needs to be registered as an Extension in the CMS.  To do this, we will follow a few steps.

1. Locate the Extensions.xml in the root of the PSOToolkit project.  A new entry is required in this file to register our new class.  The `<Extension>` can mirror the one found below:

`               <Extension categorystring="editiontask" context="global/percussion/task/" deprecated="no" handler="Java" 
                 name="perc_ExamplePostEditionTask" restoreRequestParamsOnError="no">
 		<initParam name="com.percussion.user.description">
 		  Workflows the edition
 		</initParam>
 		<initParam name="com.percussion.extension.version">1</initParam>
 		<initParam name="className">com.percussion.pso.editiontasks.PSExampleEditionTask</initParam>
 		<initParam name="com.percussion.extension.reentrant">yes</initParam>
 		<interface name="com.percussion.rx.publisher.IPSEditionTask"/>
 		<suppliedResources/>
 	</Extension>`

Updating the `<Extension>` will require that the "name" and "className" attributes are updated accordingly.

This example can also be located in the Extensions.xml document located in the root of the PSOToolkit directory.

2. From here, the project needs to be reinstalled following the same procedure outlined in the README.md file.

3. At this point, the Percussion CMS can be restarted, and our new Post-Edition Task will can be added to existing publishing editions.

## **Adding a Post-Edition Task to a Publishing Edition**

1) To add the new Post-Edition Task, navigate to the following URL: <Percussion_Root>:<port>/Rhythmyx/ui/admin
2) Navigate to the 'Publishing Design' tab
3) Select Sites --> desired_site --> Editions --> desired_edition as outlined in the image below:

![Adding a Post Edition Task](http://help.percussion.com/Assets/images/postedition.PNG)

4) Once the desired edition is selected, click 'Action --> Add Post Task' from the drop down on the top left.
5) Towards the bottom, you will be able to select the newly created Post-Edition Task.  Add the new task and click the 'save' button towards the top of the screen.

![Adding a Post Edition Task](http://help.percussion.com/Assets/images/postedition2.PNG)

At this point, the new Post-Edition Task will have been added to the desired publishing edition and will be executed when the publishing job is run.