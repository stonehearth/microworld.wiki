## Stonehearth Microworld Wiki


This wiki is intended as a starting point for modders to get their feet wet with Stonehearth's API . Thank you to the fine folks at Radiant for all your hard work and openness!

### Folder Overview

* Base Folder

microworld.lua - Base mod class, contains the real meat. Contains function for world creation, entity functions, and event handlers.

manifest.json - For information about the mod and to specify server init scripts and what appears to be root for the UI (HTML)

* worlds folder

Contains the lua scripts for creating a world. These scripts leverage the functions in microworld.lua to create and place different entities. 