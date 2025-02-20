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

### dropCarItemToInventory
 Should item added to inventory or drop an item entity when the Vehicle Relocator is used

### allowRelocatorWhileRiding
 Should Vehicle Relocator be able to use on vehicle while player is riding it

### tceDisableConfirmation
 If true, `/function tce:off` command will have 2 layer confirmation 

### useDynamicCollisonCheck
 This one cannot be changed, will get remove in later release


### playerRotateWithVehicle
 (insanely buggy) Also turns player with the vehcile when it turn 

### collisionCollideCollison
 (insanely buggy) collison node will act like a soild block to other collison

### killNearDistance
 Kill distance of `/function tce:kill/near` in blocks 

### snapVehicleRotationRange
  A positive number in degree, 0 by default, recommend not to go over 45, where the car would snap to quarderic angles 0, 90, 180, 270


  ![angles](https://github.com/user-attachments/assets/e960c47c-6369-4b37-a83c-81a65f3628e7)

## Help
`/function tce:help`<br>


Get some help



