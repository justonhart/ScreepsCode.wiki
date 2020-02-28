There are two primary modes of room operation: Harvester Mode (1) and Distributor mode (2). There is a third, partially-implemented mode (Eco. mode), but it is similar to (1) in operation. 

## Harvester mode (Pre-Storage)
For the first few controller levels, the room will be operating in Harvester mode.

Whenever a room is claimed, the roomManager module runs an initialization function. This stores certain room characteristics for easy access: the mineral type contained in the room, and the tiles from which the energy sources can be accessed. The latter is vital for creep operation, and will be elaborated upon below.

Upon claiming a room, the roomManager module finds each energy source in the room and identifies each walkable tile surrounding them. It then stores a list of those room positions as strings in memory. Whenever a creep decides it is time to gather energy, first it will ask if there is any loose energy floating in the room. If so, it will travel to that energy and pick it up. Otherwise, it will claim the closest mining position available. When this happens, that position is removed from the list and stored in the creep's memory. It will then travel to that position and begin harvesting energy.

Upon filling up its store with energy, the creep will release the mining position back to the room. That is, it will push the position back to room memory, and remove the position from its own. It will then continue to work on whatever task it is supposed to be doing.

### Creep types
There are currently four primary types of creeps that should spawn in Harvester mode. Each serves a unique function, but they can temporarily serve other roles or permanently change types if their specified function is not needed.

#### Harvester

## Distributor mode (Storage)