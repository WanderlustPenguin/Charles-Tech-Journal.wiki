## create group policy for drive mapping
* go to group policy management under tools in server manager
* create new GPO under group policy objects
* right click and edit the new GPO, and go to drive maps
* right click, create new mapped drive
* action: create, set shared folder as the network path, set drive letter to S
* go to the GPO in group policy management
* look at the right pane, go to security filtering, remove the authenticated user group, and add the sales user group
* gpupdate /force forces a new update so the effects can be seen quicker