# Spawning a player

## Player Join

On the GameManager there's a component called PlayerSpawnManagerComponent. That component has a list of SpawnPoints where it instantiate the base player "building" grid prefab.

![player grid prefab](https://github.com/user-attachments/assets/8d19f10d-04ec-4ebd-9188-b57a1eb07233)

The component use INetworkListener and so execute only on the Host, it's nothing more than a custom NetworkHelper.

It keeps a list to know on which SpawnPoint a Player Connection is placed.

A player is spawned basically like this, notice that the player must be the owner of the cells!

```csharp
public void OnActive( Connection channel )
{
    // [...] Find the spawn point to use
    // Spawn the player cell prefab
    var NewPlayerCells = PlayerCellsPrefab.Clone( SpawnPoints[SpawnIndexToUse].WorldTransform, name: $"Player - {channel.DisplayName}" );
    NewPlayerCells.NetworkSpawn( channel ); // Set the joined player as owner
}
```

## Player disconnection

When a player leave, calling INetworkListener::OnDisconnected the Component find the SpawnPoint in which that Connection was placed and free it. So regardless of how many players enter or leave the lobby, the Component should always be able to find a correct spawn for everyone.