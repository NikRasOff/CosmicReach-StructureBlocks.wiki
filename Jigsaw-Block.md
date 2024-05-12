Jigsaw Blocks allow the creation of procedurally generated structures, using [structure groups](https://github.com/NikRasOff/CosmicReach-StructureBlocks/wiki/Structure-Groups).

# How to use:
## Setting up
When placing a jigsaw block, its rotation and placement is important. When connecting, it will only connect to jigsaw blocks facing the opposite direction, and it will place that jigsaw block right in front of itself.

Upon interacting with a jigsaw block, a menu will open up. It has several fields:
- Block name. 
Jigsaw blocks will only connect to other jigsaw blocks that have the same name. Alternatively, you can set the name to "any" to make the jigsaw block ignore names when connecting.
- Structure group.
This is the structure group where the block will randomly choose the connecting structure from.
- Replace with. This is the block that the jigsaw block will be replaced with after connecting.
- Process priority. Higher process priority means that this jigsaw block will be processed before the other ones. Ties are broken based on the block's position.
- Attachment priority. If a structure has several jigsaw blocks that can be connected to, this will determine which one is chosen.
- Chain length. If a structure placed by a jigsaw block has another jigsaw block in it, that's called a chain. This determines how big that chain is. This only matters on the very first jigsaw block.
- Allow intersections. If set to true, the structure placed by this jigsaw block can be intersected by other structures, otherwise intersections are avoided.

## Placing
When placing a structure, turn on "process jigsaws". That's it.