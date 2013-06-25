A simple workflow action that sets the Revision Lock of the content item.  Once the lock has been set,
it cannot be reset.   

Under the hood, this action updates the Content Status table. 
<pre>
UPDATE CONTENTSTATUS SET REVISIONLOCK = 'Y' WHERE CONTENTID = ?
</pre>

Useful for implementations where a specific Workflow Transition triggers a permanent freeze on a given Content Item.