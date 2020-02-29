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
This type of creep does exactly what it sounds like: it focuses on solely upgrading the room controller. There will only be up to two of these early on to avoid starving your essential structures of energy.

#### Builder
This creep will spawn if there are non-wall/non-rampart construction sites in your room (walls/ramparts will be the focus of the next creep). It will work on the oldest of those construction sites.

#### Mason
This is the creep that focuses on walls and ramparts. Its highest priority for work is construction sites. Once there are no more construction sites, it will work on improving the defensive structure with the least hitpoints in the room. These creeps be spawned until all of the defensive structures in the room are up to the number of hitpoints defined for the room level. This definition is located in the room prototype file.

#### Maintenance
This creep takes care of repairing non-defensive structures. This responsibility is also held by towers, but until the room has a tower, these creeps will spawn.

### Progressing to next operating mode
Once you construct a storage structure, the harvesters will store their energy in it instead of using it to upgrade the room controller. Whenever the storage structure has at least 10,000 energy in it and the spawner has a maximum capacity of at least 750 energy to work with, the roomManager module will promote the room to mode 2, Distributor mode.

## Distributor mode (Storage)
This operation mode changes dramatically the process of energy gathering and distribution in the room. From this point on, all energy used for spawning and work should be taken from the room storage, with mining, resource distribution, and resource transportation handled by specialized creeps.

### Creep types
This operation mode is designed to be operated in for the room's lifespan. Thus, there will be several more types of creeps defined here, along with a few familiar ones.

#### Distributor
The distributor's job is to take energy from the room storage and distribute it to structures that need energy: spawners, extensions, and towers.

#### Miner
The miner is the designated energy producer for the room. It is exactly the correct size to gather all energy from each source refresh cycle without wasting any time or missing any energy. Thus, each room will only need as many miners as it has sources. 

Upon spawning, the miner will be assigned a source to go work. It will look around the source; if there is a container adjacent to the source, it will move on top of the container. If there is not, it will move to the closest open position adjacent to the source and place a construction site there. Then it will begin mining.

The miners do not have any CARRY parts on them. Whenever they mine, the energy created will just fall on the ground beneath them. However, if there is a container there, the energy will instead go into the container.

#### Transporter
The transporter's job is to gather resources produced by miners and dropped by destroyed creeps. It will first check for loose resources or non-empty tombstones in the room. If some exist, the transporter will take those resources and place them in the room storage. Otherwise, it will travel to the fullest room container and take its resources to storage.

#### Builder/Mason/Upgrader
All of these creeps are present in distributor mode. They perform the same task as they did in harvester mode, but instead of gathering energy themselves, they instead take it from room storage. The energy gathering behavior is defined in the creep prototype, so these creeps actually run the exact same code as they did in harvester mode.
**Note:** There are scaling caps on the number of each of these that a room can have. See the population code for more definition.

#### Mineral Miner
The mineral miner does exactly what it sounds like it should. It will only spawn when the room has a mineral extractor and the mineral source isn't depleted. It operates similarly to the miners.

#### Manager
This creep sits between the room's storage, nuker, terminal, and receiving link to manage their contents. Its responsibilities include:
* Taking energy out of the link to store in storage
* Managing terminal contents, and
* Filling the nuker 

**Notes:** The position that this creep sits is currently between the link and the storage. It's a sloppy implementation, but it got the job done at the time. I need to come up with a better implementation, because not all rooms necessarily will need a link. 

## Remote Mining
Normally, a room should operate at a surplus running off of the two local energy sources. However, if we increase the energy production, the spawning code should begin to spawn more upgraders, increasing the rate at which the room controller levels. To do this, we will mine energy in adjacent rooms

Currently, this process is not automated. For any remote mining to begin, you will have to decide yourself which sources in nearby rooms are idea to mine. Once you've chosen one, drop a flag on it name "addSource/XXXXXX" where XXXXXX represents the name of your room that you want to mine this source. The flag should disappear, and the room will begin spawning the remote miner.   