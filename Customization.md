# How to create your own car

**Where are vehicle files?**<br>
All vehicle files are located in `data\thescarengine\function\cars`<br>
![image](https://github.com/user-attachments/assets/6e7b8cec-9d02-420d-ad20-f79fce3b445c)

Each vehicle file have to contains:<br>
![image](https://github.com/user-attachments/assets/e36e40b0-58f6-474a-bf85-3dc66dd37888)<br>

## `bone.mcfunction`
Sets of tp commands to make up the car shape <br>
```mcfunction
tp @s[tag=<unique_part_tag>] ^<side offset> ^<vertical offset> ^<forward offset>
```
This is an example taken from pickup-double-cab

```mcfunction
#pickup-double-cab

#collision
tp @s[tag=datapack.thescarengine.car.parts.collision.0] ^0.95 ^-0.2 ^2.12 0 0
tp @s[tag=datapack.thescarengine.car.parts.collision.1] ^-0.95 ^-0.2 ^2.12 0 0
tp @s[tag=datapack.thescarengine.car.parts.collision.3] ^0.95 ^-0.2 ^-1.62 0 0
tp @s[tag=datapack.thescarengine.car.parts.collision.2] ^-0.95 ^-0.2 ^-1.62 0 0

#car
tp @s[tag=datapack.thescarengine.car.parts.wheel.0] ^0.95 ^0.160 ^2.12 0 0
tp @s[tag=datapack.thescarengine.car.parts.wheel.1] ^-0.95 ^0.160 ^2.12 0 0
tp @s[tag=datapack.thescarengine.car.parts.wheel.2] ^0.95 ^0.160 ^-1.62 0 0
tp @s[tag=datapack.thescarengine.car.parts.wheel.3] ^-0.95 ^0.160 ^-1.62 0 0

#seat
tp @s[tag=datapack.thescarengine.car.parts.driver_seat] ^-0.50 ^0.38 ^0.50

#passenger seat
tp @s[tag=datapack.thescarengine.car.parts.seat.1] ^0.50 ^0.38 ^0.50
tp @s[tag=datapack.thescarengine.car.parts.seat.2] ^-0.50 ^0.38 ^-0.56
tp @s[tag=datapack.thescarengine.car.parts.seat.3] ^0.50 ^0.38 ^-0.56
tp @s[tag=datapack.thescarengine.car.parts.seat.4] ^0.0 ^0.6 ^-1.75
tp @s[tag=datapack.thescarengine.car.parts.seat.5] ^0.0 ^0.6 ^-2.6

#color body
tp @s[tag=datapack.thescarengine.car.parts.dye_part.0] ^ ^0.2 ^2

#required
execute on passengers run data modify entity @s Rotation[0] set from storage thescarengine:temp data.temp.rot


```

## `display.mcfunction`


Sets of `item_display` summon command to summon parts of vehicle with tags<br>


```mcfunction
summon item_display ~ ~ ~ {Tags:["tag1","tag2","etc"]}
```

The `item_display` tags can be anything, some tag might have unique behavior.<br>

### `datapack.thescarengine.car.parts.pivot`
Define where the vehicle's rotation would be, each vehicle's required one if them.<br>
Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Tags:["datapack.thescarengine.car.parts.pivot"]}
```

### `datapack.thescarengine.car.parts.turn_wheel`
- passengers on this entity will 'turns' as the car turn, angle are corresponding to wheel_turn in car's settings
Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Tags:["datapack.thescarengine.car.parts.turn_wheel"]}
```

### `datapack.thescarengine.car.parts.wheel`
- passengers on this entity will 'rotate' as the car moves, speed are corresponding to wheel_rot in vehicle's settings.
- not require<br>
Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Tags:["datapack.thescarengine.car.parts.turn_wheel"]}
```

### `datapack.thescarengine.car.parts.collision`
- this entity do not need any passengers
- entity with this tag will not pass though non-passable block, keeping to whole car where it should be.
- collision is a point NOT AREA
- collision size cannot be change (you have to use multiple of them)
- require at least 1 (to not fall though to ground)


Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Tags:["datapack.thescarengine.car.parts.turn_wheel"]}
```


### `datapack.thescarengine.car.parts.driver_seat`
- IMPORTANT
- This is where whole car's data are store
- Player who rides this entity have control over the car's movment.
- REQUIRE ONLY 1 FOR EACH CAR.


Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Tags:["datapack.thescarengine.car.parts.driver_seat"], transformation: [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]}
```


### `datapack.thescarengine.car.parts.ride_interaction`
- ******only interaction can use this tag
- Interactions need to be riding on other entity
- When a player interacts with an entity, if no other player is already riding it, the interacted player will mount the entity.
- Should be use with rideable car parts


Example:
```mcfunction
summon minecraft:item_display ~ ~ ~ {Passengers:[{id:"interaction",width:.5f,height:.5f,Tags:["datapack.thescarengine.car.parts.ride_interaction"]}],Tags:["datapack.thescarengine.car.parts.driver_seat"], teleport_duration: 1, transformation: [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]}
```







## `give.mcfunction`


`settings.mcfunction`


`summon.mcfunction`



## car settings

## car node system