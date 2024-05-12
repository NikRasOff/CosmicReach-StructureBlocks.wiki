[Structures](https://github.com/NikRasOff/CosmicReach-StructureBlocks/wiki/Structure) and [structure groups](https://github.com/NikRasOff/CosmicReach-StructureBlocks/wiki/Structure-Groups) can be included in quilt mods.

# Structures
1. Place structures in resources/assets/(your mod)/structures
2. In the initializer method, load the structure using `Structure.loadStructure(structure_id)`
3. Then, register the structure using `StructureBlockRegistries.STRUCTURES.register(structure_id, structure)`
4. Done!

# Structure Groups
1. Place structure groups in resources/assets/(your mod)/structure_groups
2. In the initializer method, load the structure using `StructureGroup.loadStructureGroup(group_id)`
3. Then, register the structure group using `StructureBlockRegistries.STRUCTURE_GROUPS.register(group_id, group)`
4. To make it less painful, you can use `group.loadAllStructuresInGroup` to automatically load all necessary structures
5. Done!