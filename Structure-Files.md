## Overview
SkyblockX uses a custom worldedit style binary file system similar to schematics. <br/>
WorldEdit's schematic system is bloated and has a large amount of versions which cause major inconsistensies, because of this, SkyblockX has it's own system.

### Structure File System
The way the structure file system works is very similar to WorldEdit. <br/>
We utilize binary file streams to encode blocks and chests including the chest inventories.
The file format is not fully complete yet, if you run into any issues with it, [feel free to open a issue](https://github.com/illyria-io/SkyblockX/issues). 

### Default Island
SkyblockX comes with a default island, which is automatically exported to the `/plugins/SkyblockX/stuctures` folder if none is found on island creation.

### Custom Structure File


