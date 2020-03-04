This operation mode changes dramatically the process of energy gathering and distribution in the room. From this point on, all energy used for spawning and work should be taken from the room storage, with mining, resource distribution, and resource transportation handled by specialized creeps.

In addition, this is the operation mode that contains code for the later structures. Currently, only terminals have been written for, and they aren't entirely robust yet. More work needs to be put into them for a good resource distribution system. Labs, Factories, Power Spawners, and Observers still need to be written in.

## Creep types
This operation mode supports more powerful functions. There are several more types of creeps defined here, along with a few familiar ones.

#### Distributor
The distributor's job is to take energy from the room storage and distribute it to structures that need energy: spawners, extensions, and towers. If nothing needs energy, it will pick up loose energy in the room or gather from miners.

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

**Notes:** The position that this creep sits is currently between the link and the storage. It's a sloppy implementation, but it got the job done at the time. I need to come up with a better implementation, because not all rooms necessarily will need a link. Perhaps just saving a manager location in the form of a string will work. 

## Structures
Each of the later-game structures require complex code to perform their functions. As said above, currently many of these aren't implemented.

#### Terminal
The terminal is used by roomManager to transfer energy to rooms in need and sell excess minerals.

The current implementation of energy transfer is to find the which room out of all of mine with terminals has the least energy.