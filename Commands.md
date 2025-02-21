**!!**
**Don't be confused with `thescarengine:...` that's developer stuff !!**

TCE Commands required op since it use `/function` to run commands

## Shortcut book
`/function tce:`<br>
Get a very handy command book


## Enable
`/function tce:on`

Enable + Setup main datapack system, this is required to use any system or items of this datapack.

## Disable
`/function tce:off`

Disable main datapack system

![](https://github.com/user-attachments/assets/cd37dbad-7d70-4f1b-922d-dd013392a6f4)<br>
(basically uninstall the datapack)
This will remove all scoreboards, vehicles



## Give Item
`/function tce:give/...`

Add a TCE item to the player's inventory.<br>
Example: `/function tce:give/sedan`

## Summon
`/function tce:summon/...`

Summon a vehicle at player's position and rotation.<br>
Example: `/function tce:summon/sedan`

## Kill
`/function tce:kill/...`
 - near<br>
Kill a nearest vehicle from player's position in radius of `killNearDistance`

 - all<br>
Kill all loaded vehicles

## Info
`/function tce:info`

Get information about data and resource pack version.<br>
![](https://github.com/user-attachments/assets/d289d358-107c-48af-9ae4-1d75593fe69d)

## Status
`/function tce:status`

Get activeness status of TCE.<br>
![](https://github.com/user-attachments/assets/83ff936d-e8d3-4a4d-93b8-963bdc6d44b0)

## Config
`/function tce:config`

TCE gamerules (clickable)<br>
![](https://github.com/user-attachments/assets/c4658de4-c9fe-40e1-81fd-6ddbb8d61559)

## Configuration Options

### `dropCarItemToInventory`
Determines whether the item should be added to the inventory or dropped as an entity when using the Vehicle Relocator.

### `allowRelocatorWhileRiding`
Allows the Vehicle Relocator to be used on a vehicle while the player is riding it.

### `tceDisableConfirmation`
If set to `true`, the `/function tce:off` command will require two confirmation steps before executing.

### `useDynamicCollisionCheck`
This setting cannot be changed and will be removed in a future update.

### `playerRotateWithVehicle` *(Experimental, buggy)*
Makes the player rotate along with the vehicle when it turns.

### `collisionCollideCollision` *(Experimental, buggy)*
Collision nodes will behave like solid blocks when interacting with other collision nodes.

### `killNearDistance`
Specifies the kill range (in blocks) for the `/function tce:kill/near` command.

### `unloadVehicleAfterTicks`
Amount of ticks before vehicle unload after no inputs, defaulting to `100`.

### `snapVehicleRotationRange`
A positive range in degrees, defaulting to `0`. Recommended not to exceed `45`. When set, the vehicle will attempt to snap its rotation to the nearest right angle (`0°`, `90°`, `180°`, or `270°`).

 <img src="https://github.com/user-attachments/assets/e960c47c-6369-4b37-a83c-81a65f3628e7" width="300">


## Help
`/function tce:help`<br>


Get some help



