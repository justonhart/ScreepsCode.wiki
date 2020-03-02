Normally, a room should operate at a surplus running off of the two local energy sources. However, if we increase the energy production, the spawning code should begin to spawn more upgraders, increasing the rate at which the room controller levels. To do this, we will mine energy in adjacent rooms

Be warned, this implementation is functional, but some aspects of it certainly aren't ideal. There were a lot of shortcuts taken during implementation. Things like remote room defending and remote transporter AI need to be improved.

### Setting up remote mining
Currently, this process is not automated. For any remote mining to begin, you will have to decide yourself which sources in nearby rooms are ideal to mine. Once you've chosen one, drop a flag on it named "addSource/XXXXXX" where XXXXXX represents the name of your room that you want to mine this source. The flag should disappear, and a miner for the remote source should begin spawning.

#### Remote Miners
Once the miner spawns, it will move to the source you marked, and place a construction site for a container beneath itself. It will mine and work on the site until the container is completed. Once it is finished, it will act similarly to the designated miners in your rooms, staying on the container and constantly mining. In addition to that, it will keep the container it mines on repaired. 

#### Remote Transporters
Remote transporters carry energy produced by the remote miners back to the home room storage. Additionally, they build and repair roads in remote mining rooms using energy they gather from the miners. If they encounter a link in the home room on their way to room storage, they will deposit their energy in the link and return back to the miner to pick up more energy. (The idea behind this is that there should be a central link to receive the energy, and a manager to transfer the energy to storage.) 

#### Reservers
The reserver keeps the room reserved to you. This increases the amount of energy that can be extracted from each source, and prevents opponents from claiming or building in the room. They will spawn if a remote mining room is not reserved by you or if your reservation drops to below 500 ticks.

#### Counter-terrorists
These are the defenders of your remote mining operation. Currently, if a remote mining creep takes damage, it will send a distress signal. This signal will prevent all remote mining creeps from spawning, and will signal the room to begin spawning defensive units to remove any enemies from the area.

**Note:** This code was written prior to invader strongholds being implemented, thus there is currently no logic to spawn Counter-terrorists to destroy Invader Cores. This needs to be done soon.
