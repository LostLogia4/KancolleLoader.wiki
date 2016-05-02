## Version 1.18 beta
* Implementation of furniture graph.

## Version 1.16 beta
* Implementation of arrayed armament ID.

## Version 1.15 beta
* Implementation of shipgraph minifier

## Version 1.12 beta
* Implementation of loading completed message.
* Implementation of title voice line loading (including NPC Akashi and Ooyodo's lines).
* Fixed the loadshipcg to properly reference api_version array.
* loadshipcg now omit version params at version 1.

## Version 1.1 beta
* Implementation of interface.js with internal local variable
* Implemented expiry date detection mechanism.
  * Based on estimated maintenance schedule, NOT always accurate
* Renamed blacklist.js to maintenance.js to accommodate expiry date variable.
* Renamed raw.js to shipgraph.js
* Removed swf files from furniture.js
* Updated readme.txt
* Added kcsload.js as experimental library

## Version 1.0 Release
* Each loading codes are now divided into their own functions.
* loadshipcg() function now uses img instead of embed tag to bypass flash rendering.
* Registered a blacklist filter for loadshipcg() function.
* Implemented a bypass filter for damecon.
* Fixed useitem link generator.

## Version 1.0 alpha
* Implementation of dynamic link generation. (grats [Dragonjet](https://github.com/dragonjet))

## Version 0.01
* Implementation of static BGM links