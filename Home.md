Welcome to the OpenRA-Engine for OW wiki!

Main page for all changes to the Engine for our mod: [Engine Changes](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Engine-Changes)


***
Here's some little helpful tips when understanding certain fields in trait/projectile/warhead properties.

| Value type | Meaning | Example |
| --- | :--- | :--- |
| WDist | Distance in world units, 1024 or 1c0 = 1 cell | `Range: 2c512` = 2536 |
| WVec (X,Y,Z) | 3 dimension vector in world units. 1024 = 1 cell | `Offset: 512,0,1024` would appear above the actor by 1 cell, and half a cell in front of it. |
| WAngle | 1D angle. 1024 = 360 degrees. | `Facing: 0` would have an actor facing north. |
| CVec (X,Y) | 2 dimension vector in world cells. An important thing to take note of with buildings, is that their 0,0 CVec point is always on the top left. | `Offset: 1,1` would spawn on the bottom right corner cell of a 2x2 structure, and in the center of a 3x3 structure.


Table for angles:
| |  | North | ||
|:---: | :---: | :---: | :---: |:---:|
| | 896 | 0 | 128 ||
| West | 768 | X  | 256 | East |
| | 640 | 512 | 384 ||
| | | South| ||

Building footprints:
| Symbol | Meaning|
|:---: | :--- |
| x | Occupied |
| X | Occupied, untargetable cell |
| = | Occupied, passable |
| + | Occupied, passable only during transit |
| _ | Empty | 

Cluster warhead footprints:
| Symbol | Meaning|
|:---: | :--- |
| x | Potentially targeted cell |
| X | Always targeted cell |
| _ | Empty | 
