# Spawning a player

## Player Join

On the GameManager there's a component called PlayerSpawnManagerComponent. That component has a list of SpawnPoints where it instantiate the base player "building" grid prefab.

![player grid prefab](https://github.com/user-attachments/assets/8d19f10d-04ec-4ebd-9188-b57a1eb07233)

The component use INetworkListener and so execute only on the Host. It's basically a custom NetworkHelper, which is the object the wiki suggest to spawn players.

It keeps a list to know on which SpawnPoint a Player Connection is placed.

A player is spawned basically like this, notice that the player must be the owner of its cells!

```csharp
public void OnActive( Connection channel )
{
    // [...] Find the spawn point to use
    // Spawn the player cell prefab
    var NewPlayerCells = PlayerCellsPrefab.Clone( SpawnPoints[SpawnIndexToUse].WorldTransform, name: $"Player - {channel.DisplayName}" );
    NewPlayerCells.NetworkSpawn( channel ); // Set the joined player as owner
}
```

## Player objects

For clarity and simplification every player-owned object, as a siege and its projectile, it's child of the cell prefab. In this way every player-object is under the same parent and it's easily identifiable. The siege projectiles are child of the cell prefab too as said, not of the siege, this is because if you spawn a projectile as child of the siege machine it would rotate left/right with it! (yes I did this rookie mistake the first time)

## Player disconnection

When a player leave, calling INetworkListener::OnDisconnected the Component find the SpawnPoint in which that Connection was placed and free it. So regardless of how many players enter or leave the lobby, the Component should always be able to find a correct spawn for everyone.

Every player-owned object is destroyed when the player leaves, so the cell prefab, the siege machines and the projectiles.