## Stonehearth Microworld Wiki

This mod will help modders generate small test worlds and serves as a good starting point for modders.

This wiki is intended as a starting point for modders to get their feet wet with Stonehearth's API . Thank you to the fine folks at Radiant for all your hard work and openness!

### Folder Overview

* Base Folder

microworld.lua - Base mod class, contains the real meat. Contains function for world creation, entity functions, and event handlers.

manifest.json - For information about the mod and to specify server init scripts and what appears to be root for the UI (HTML)

* worlds folder

Contains the lua scripts for creating a world. These scripts leverage the functions in microworld.lua to create and place different entities. 

### Useful Links

There are already quite a few resources at your disposal.
* [Modding Stonehearth Discourse](http://discourse.stonehearth.net/c/modding)
* [Discourse Modding FAQ](http://discourse.stonehearth.net/t/stonehearth-modding-faq/5313)
* [Mixinto and overrides](http://discourse.stonehearth.net/t/taking-questions-about-mixintos-and-overrides/5229)

Although the following links are linked to in other places, these are older articles that really help explain how things are setup.
* [Entity/component framework](http://stonehearth.net/2013/11/12/behind-the-scenes-with-bush-4/) 
* [Mixinto and Override Concepts](http://stonehearth.net/2014/01/14/desktop-tuesday-a-peek-inside-the-modding-api/)