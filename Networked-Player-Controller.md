# Creating a Player Controller Script

### Pre-Recs 

1. Basic Scene Setup
2. Player Prefab
3. Blank Player script created

***

There are 2 ways to sync transforms, positions, and rotations.

**Mirror component**

Add a network transform component to the player. This will do all the server calculations.

**Client Authority** - Whether the client has authority to move the object

In your script change `MonoBehaviour` to `Network Behaviour` and add `using Mirror` to the top.

Now we can check if the client has authority over the object

`if (!hasAuthority){ return; }`

The `[Client]` attribute will make sure that this method is only called on the client.

