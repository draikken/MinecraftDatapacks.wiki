Repository for the datapacks I've written.

## warp_gates

Allows for teleporting between warp gate structures. A warp gate is built with a lever, a lodestone block, two deepslate tile stairs, and four deepslate tile blocks in the following structure. The direction that the structure is built in does not matter.

![Warp Gate structure](https://i.imgur.com/rOyYGSA.png)

When walking through the structure with the lever unpowered, the player's coordinates will be saved. When walking through the structure with the lever powered, the player will be teleported to the saved coordinates, and the coordinates of the structure they teleported from will be saved so that they can return. Teleporting works across all vanilla dimensions.

Saving coordinates and teleporting can only be done once each every five seconds, to prevent chat from being spammed and from teleport loops if the destination lever is powered respectively.