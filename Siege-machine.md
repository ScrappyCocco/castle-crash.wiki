# Building the machine

## Input

There's a component on the GameManager called SiegeInputComponent that does a raycast to find the building cell you are hovering. It checks that you can only select cells that `tr.GameObject.Network.IsOwner`, so that are yours. When a hovered cell is clicked, the selected cell is kept as reference and the Player change state to PlayerState.Placing to change the UI.

When you click the UI button (the UI code is basically self-explanatory) the GameManager spawn the Siege Prefab more or less like this

```csharp
public void SpawnSiege( SiegeCellComponent CellComponent, GameObject SpawnPositionObject, GameObject Prefab )
{
    var NewSpawnedSiege = Prefab.Clone( SpawnPositionObject.WorldPosition );
    NewSpawnedSiege.WorldRotation = SpawnPositionObject.WorldRotation;
    NewSpawnedSiege.SetParent( CellComponent.GameObject ); // Set the game object as child of the cell
    NewSpawnedSiege.NetworkSpawn( CellComponent.Network.Owner ); // The owner of the siege must be the same of the cell!
    // Player is now editing
    PlayerState = PlayerState.Editing;
}
```

## Siege Prefab

![siege prefab screenshot](https://github.com/user-attachments/assets/9a3db6cc-ea11-4148-a142-45c34a8f8828)

A siege prefab is pretty easy, it doesn't have any collision, it's made of:

* Model Renderer: it draws the model;
* SiegeMachineComponent: the component that fire the projectile, contains fire settings, the fire location to spawn the projectile and the fire prefab;
* FireLocation: a GameObject used as Transform to use as place to spawn the Projectile.

# Changing the machine values

When a siege is spawned or when a cell with a siege is selected, the Player change state to PlayerState.Editing.

The UI code is pretty simple, it's just a bunch of buttons that calls methods on the `SiegeInputComponent`, this because it's that input component that keep a reference to the currently selected cell to call functions on it.

# Adding a new siege

If you want to add a new siege machine, let's say for example a cannon or a mortar, you just need to make a new prefab like the others and add the code to the UI and to the GameManager to spawn it, it's pretty easy.

# Firing

The Siege is executed locally on the client that owns it and replicated to the others. Every N seconds it fire a projectile. The projectile is spawned on FireLocation and a force is added on its rigidbody to fire it.

Right now it's already spawned with the forward vector toward the trajectory, of course it would have been more interesting to make the trajectory more accurate or even show it, but this does the job. I thought that showing the trajectory would have made everything too easy.

![fire trajectory](https://github.com/user-attachments/assets/b246f4d4-0669-4de9-b1c4-ce07475f537e)

# Projectile

![projectile screenshot](https://github.com/user-attachments/assets/ca923e9c-3aca-4d23-83a0-c249358c2075)

A projectile is a Ball with some logic, executed on the client that fired it.

## Projectile hit

The projectile use `Component.ICollisionListener` to listen to collisions.

* If the hit object has the tag "destructible" is a castle piece, so it checks for MinHitSpeedToBreak, if we have enough speed it calls `CastleDestructibleComponent.Break()`. This is done so if the projectile rolls against something at a very low speed it must not break it;
* If the hit object has the tag "destructible_prop" is a castle prop like a flag, we don't need a MinHitSpeed for that, so we just call `CastleDestructibleComponent.Break()`.
* If the hit is a debris nothing happens;
* If "BreakOnImpact" is true (true by default) and the hit was not a prop, the projectile Break() (see explanation at the end).

## Projectile despawn

To reduce the number of active rigidbodies, the projectile despawn after LifetimeTimer. 

There was an idea to count the Lifetime only when `RigidbodyComponent.Sleeping || RigidbodyComponent.AngularVelocity.IsNearZeroLength` but that took too much time before despawning the projectile, because it kept being moved from debris or other projectiles.

## Projectile break

Another problem was that a projectile, once hit something, would fall down and hit and break something else. This was not logically wrong, but I didn't like it very much. Because of that the Projectile is also a CastleCustomPropComponent, so when the projectile Hit something, Break() is called breaking the model with a more visually appealing effect, in my opinion.
