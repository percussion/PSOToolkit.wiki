This is the legacy version of the PSOWFActionDispatcher. 
  <p>
  For new implementations consider the [PSOSpringWorkflowActionDispatcher](https://github.com/percussion/PSOToolkit/wiki/PSOSpringWorkflowActionDispatcher)
  instead. 
  <p>
  To use this version.
 <ul>
 <li>Log into the Content Explorer.</li> 
 <li>Go to the Workflow tab</li>
 <li>Select the Workflow that will use the dispatcher (note the workflow ID)
 <li>Select the State that will contain the transition with the dispatcher
 <li>Select the Transition to apply the dispatcher to (note the transition ID)
 <li>Save the Transition</li>
 </ul>
 <p>
 In the file system:
  <ul>
  <li>Go to rxconfig/Workflow and open dispatcher.properties
  <li>Create a new line for each transition that uses the dispatcher: 
  <pre>
   Sample: 5|4:psoSampleWFAction,sys_TouchParentItems
  WFID|TRID:wfAction, wfAction
 </pre>
  </ul>