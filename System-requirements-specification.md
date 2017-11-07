## Brief requirements specification

Kanban board should use TeamForge REST API (https://forge.collab.net/apidoc/swagger/) to gather artifacts on current group tasks. Each artifact should contain information on **person assigned, title, description, date** - this should be checked prior design phase.

Built webpage should import all of the artifacts from ABB Ports TeamForge server and allow **administrator** to filter them on different labels where the selected items should appear on Kanban board. Administrator should also be able to **create swim lanes, categories, sub-categories as well as moving (drag and drop function) the cards.**

??Any user should be able to claim an unclaimed card (through TeamForge?)and move it around on the board, but only into columns with empty slots (and should not be able to move cards claimed by someone else?).??

Login should be available with credentials used from TeamForge REST API. All users should, after login, see current state of Kanban board.

State of Kanban board should be saved with each change.

It should be possible to host a web page on Linux (using web server like nginx).

No syncs back to TeamForge should be done.

[[Questions for the customer]]
