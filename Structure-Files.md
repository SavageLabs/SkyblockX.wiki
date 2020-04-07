## Overview
SkyblockX uses a custom worldedit style binary file system similar to schematics. <br/>
WorldEdit's schematic system is bloated and has a large amount of versions which cause major inconsistensies, because of this, SkyblockX has it's own system.

### Structure File System
The way the structure file system works is very similar to WorldEdit. <br/>
We utilize binary file streams to encode blocks and chests including the chest inventories.
The file format is not fully complete yet, if you run into any issues with it, [feel free to open a issue](https://github.com/illyria-io/SkyblockX/sbxsues). 

### Default Island
SkyblockX comes with a default island, which is automatically exported to the `/plugins/SkyblockX/stuctures` folder if none is found on island creation.

### Custom Structure File
To create an island structure file first you need to build an island. <br/>
Notice the 2 stone blocks I added as anchor points for the minimum and max location.
![](https://i.imgur.com/MSYy20p.png)

Next, we will set these anchor points.
Type `/sbx pos 1` and right click the first block.
![](https://i.imgur.com/pq8ulGZ.png)
Now do the same for `/sbx pos 2` but use the other anchor.
Now you have selected a cuboid, delete the blocks for the anchor points by breaking them.
Next go stand where you want the player to spawn.
![](https://i.imgur.com/2aKJD7F.png)
Then run `/sbx savestruct <name>`, so for example `/sbx savestruct island-2`

Now you can test if it was saved correctly by using `/sbx pastestruct <name>`.

This can now be used in the island create gui configuration.

