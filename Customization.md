# How to create your own car

**Where are vehicle files?**<br>
All vehicle files are located in `data\thescarengine\function\cars`<br>
![image](https://github.com/user-attachments/assets/6e7b8cec-9d02-420d-ad20-f79fce3b445c)

Each vehicle file have to contains:<br>
![image](https://github.com/user-attachments/assets/e36e40b0-58f6-474a-bf85-3dc66dd37888)<br>

`bone.mcfunction`
Sets of tp commands to make up the car shape <br>
```mcfunction
tp @s[tag=<unique_part_tag>] ^<x> ^<y> ^<z>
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

`customfunc.mcfunction`


`display.mcfunction`


`give.mcfunction`


`settings.mcfunction`


`summon.mcfunction`



## car settings

## car node system