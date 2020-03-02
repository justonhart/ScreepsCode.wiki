### Room Selection & Requirements
When you decide it's time to colonize a new room, all you need to do is drop a flag named "claimFlag" in your selected room. Flag placement is important; where you place the flag is where the room's first spawner will be constructed. Once the flag is placed, the empireManager module decide which of your rooms the colonization efforts will launch from. The current requirements for the colony launch room are:

1. The launch room must be in Operating Mode 2,
2. The launch room must be in an economically stable state, and
3. The launch room must be within 11 rooms of the target room.


### The Voyage
Once you place the flag and one of your rooms is selected for the colony launch, that room will begin spawning the party. It will consist of a claimer and two colonizers. The claimer will claim the target room for your empire, and the colonizers will work on constructing your spawn. First, however, they need to reach their destination.

The party will use default AI to travel to the target room, pathing to the flag. However, their default pathing will sometimes take them through unfriendly territory, sending them to their demise. Should this be an issue, you can more precisely dictate their pathing using waypoint flags. To do so, create a flag named "waypoint1", and the creeps will first travel to a position that is adjacent to that flag before continuing on to their next target. You can place as many waypoint flags as you want, and they will travel to each of them in ascending order, with the claim flag being their final destination.

### Getting Established
Once the party arrives at their destination, each of them will begin doing their part toward successful colonization.

The claimer will travel to the controller and claim it. Once this is done, the claimFlag will be replaced with a colonizeFlag. Additionally, at this position, a construction site for the room's spawner will be placed at the same position as the flag.

The colonizers will begin gathering energy to work on the spawn from either leftover storage units from previous inhabitants or energy nodes in the room. Should a colonizer die, a new one will be spawned to replace it back at the colony launch room, and it will have to make the same journey as its predecessors.

When the spawn is finished, the colonization process is complete. The colonizeFlag is removed, the colonization-related memory elements are deleted, and the colonizers change their role to harvesters.