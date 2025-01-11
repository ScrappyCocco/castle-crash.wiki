# Prop

As we discussed in the Model import page, a breakable model has to be a [Prop](https://sbox.game/dev/api/Sandbox.Prop). A broken piece from a Prop is a [Gib](https://sbox.game/dev/api/Sandbox.Gib) which essentially is still a Prop except it disappears after a determined amount of time. If you have read the other page, the time is the Fade Time we saw in the [Model import page](https://github.com/ScrappyCocco/castle-crash/wiki/Model-import-and-setup).

Let's have a look a the Prefab

![wall model prefab](https://github.com/user-attachments/assets/545d9ee2-cbc4-4118-a2a2-1c675248cba8)

## CastleCustomPropComponent

As the name suggests, this Component is a game-derivation of Prop. I used it to change some Prop or Gib data.

### Custom-Break

The main difference is the re-definition of the Kill() method, which is the one that break the model. This is done so I can create the Gibs in my local code and edit their data, in this case the most important one is the Material, to switch from the standard material that looks bad on the pieces to the standard simple color material. I also change the Gib Mass, but that's just a test to make them move more when hit by a projectile, this is because every Model and so also every Gib has a calculated Mass based on the side and the collider, that's usually a value too high.

So as you can see from the screenshot I have "CustomPropData" that includes:

* BrokenPiecesMaterialGroup: The material to use on the Gibs when the Prop is broken;
* LocalForceDefaultPropKill: If this Prop should call the default Prop.Kill() method instead of using the custom one;
* SurfaceNameForSoundToPlay: This is a field used to specify the surface sound to play when the model is broken, it's a simple logic copied from the base Prop class for completeness because the base method is private, but is not used.

## CastleDestructibleComponent

This is the base component used in game logic, is abstract with a virtual Break() function. The function is [Rpc.Broadcast] so every connected client execute the Break logic on its end. The components explained under here inherit from this component.

As written in the code file [CastleDestructibleComponent.cs](https://github.com/ScrappyCocco/castle-crash/blob/main/castle_crash/code/Game/Castle/CastleDestructibleComponent.cs) the [Rpc.Broadcast] may not work correctly if the Client receive the GameObject.Destroy() information from the Host before the Break() call. A solution might be to make the owner hide the GameObject locally and wait a few more seconds before destroying it, giving the Clients enough time to receive the Rpc.

### CastleDestructiblePieceComponent

This is the component for every castle destructible piece, basically when Break() is called it calls CastleCustomPropComponent.Kill();

However the main problem with that logic was that if you hit the base of a tower you would break that and the rest would remain there flying. To give a sense of destruction and to try to avoid that problem, when a CastleDestructiblePieceComponent breaks, if the boolean you see in the screenshot above is true (by default it is) it try to cause a chain destruction above itself by firing a raycast, if that raycast hits another CastleDestructibleComponent we are going to break that too. That allow to hit the base of a tower and destroy all the tower, flags included.

It might not be very precise because raycast are a little hard to visualize, but it does the job decently.

![chain hit raycast example](https://github.com/user-attachments/assets/00a38231-4ea8-4fe7-9d44-a73855d96dae)

### CastlePhysicsPropComponent

This component is used on map props as for example all the Flags and the Banners on the Castle. When Break() is called it activate the physics on the model, making it move and fall.

![castle physics prop component](https://github.com/user-attachments/assets/56872438-a15c-4c23-92ff-346b07004faf)




