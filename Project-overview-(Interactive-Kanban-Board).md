# Interactive kanban board
ABB Ports, developing automation and electrification for container terminals, is in the need of a digital Kanban board. Change requests are not automatically reflected on the team’s whiteboard it is instead a very time consuming manual process to write down tasks on post-it notes and put them on the whiteboard. For change request management Collabnet TeamForge is used which has a REST API available for extension. 

The goal with this project is to create a digital Kanban board that use data from Collabnet TeamForge and updates in the Kanban board are pushed back to the TeamForge server. The Kanban board must be configurable for multiple development teams.

The kanban board should be available as a web application for the team at ABB. The administrator and regular team member should have different view based on what  they login as. Administrator should be able to see a more detailed version of the kanaban board and manage it. Users of the interactive kanban board should be able to drag and drop the task for moving between different states. 
The interactive kanbanboard should be available from different computers and one of the the important thing is that the web application should use some kind of caching system.
