# Basic Networked Scene

**Make sure you have the mirror files downloaded**

Download:(other project link with sprites) for some basic assets

1. Create an empty object named Network Manager
2. Add the network manager script component. 

**Make sure it is the Mirror one not the UNET one. The Mirror one has a black icon**

3. In addition to the network manager component, also add a network manager HUD. This allows us to start and connect. You can make a custom HUD later on.
[Put hud pic here]
4. Now we need a player prefab. You can either construct your own or use one provided to you.

**Every networkable object needs a NetworkIdentity component attached** This is what tells the server what type of object it is.

5. place the player prefab into the networkmanager script.

Once this last part is done you can build a client and connect on your LAN. Congrats you have just successfully made a multiplayer game! While we have this working there are still some issues like players spawning on top of each other and no gameplay. The next page will instruct how to make a player controller and we can code in movement.

[Networked Player Controller](https://github.com/CyPH3RSkULL5/MirrorNetworkingNotes/wiki/Networked-Player-Controller)



