There are two primary modes of room operation: Harvester Mode (1) and Distributor mode (2). There is a third, partially-implemented mode (Eco. mode), but it is similar to (1) in operation. 

## Harvester mode (Pre-Storage)
For the first few controller levels, the room will be operating in Harvester mode.

Whenever a room is claimed, the roomManager module runs an initialization function. This stores certain room characteristics for easy access: the mineral type contained in the room, and the tiles from which the energy sources can be accessed. The latter is vital for creep operation, and will be elaborated upon below.

Upon claiming a room, the roomManager module finds each energy source in the room and identifies each walkable tile surrounding them. It then stores a list of those room positions as strings in memory. Whenever a creep decides it is time to gather energy, first it will ask if there is any loose energy floating in the room. If so, it will travel to that energy and pick it up. Otherwise, it will claim the closest mining position available. When this happens, that position is removed from the list and stored in the creep's memory. It will then travel to that position and begin harvesting energy.

Upon filling up its store with energy, the creep will release the mining position back to the room. That is, it will push the position back to room memory, and remove the position from its own. It will then continue to work on whatever task it is supposed to be doing.

### Creep types
There are currently five primary types of creeps that should spawn in Harvester mode. Each serves a unique function, but they can temporarily serve other roles or have their type changed if their specified function is not needed.

#### Harvester
This is the type of the very first creep that is spawned. Its primary function is to gather energy to refill structures that need energy: spawners, extensions, and towers. Upon spawning, it will gather energy, and upon filling up, it will find the closest structure that needs to be refilled and deliver the energy to it. Should there be no structures that need a refill, it will instead use the energy it has to upgrade the room controller. There will be more of these creeps than of any other type in your room. If for whatever reason, the spawning algorithm decides that another harvester is need and there isn't enough energy to spawn one, it will convert some other type of creep to harvester.

#### Upgrader
This type of creep does exactly what it sounds like: it focuses on solely upgrading the room controller. There will only be one of these early on to avoid starving your essential structures of energy.

#### Builder
This creep will spawn if there are non-wall/non-rampart construction sites in your room (walls/ramparts will be the focus of the next creep). It will work on the oldest of those construction sites.

#### Mason
This is the creep that focuses on walls and ramparts. Its highest priority for work is construction sites. Once there are no more construction sites, it will work on improving the defensive structure with the least hitpoints in the room. These creeps be spawned until all of the defensive structures in the room are up to the number of hitpoints defined for the room level. This definition is located in the room prototype file.

#### Maintenance
This creep takes care of repairing non-defensive structures. This responsibility is also held by towers, but until the room has a tower, these creeps will spawn.

### Progressing to next operating mode
Once you construct a storage structure, the harvesters will store their energy in it instead of using it to upgrade the room controller. Whenever the storage structure has at least 10,000 energy in it and the spawner has a maximum capacity of at least 750 energy to work with, the roomManager module will promote the room to mode 2, Distributor mode.

## Distributor mode (Storage)
This operation mode changes dramatically the process of energy gathering and distributing in the room. From this point, all energy used for spawning and work should be taken from the room storage, with mining handled by specialized creeps.

### Creeps
#### Distributor
