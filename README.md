# MC-MACE-Addon

.saves / [dünyanın_ismi] / datapacks

mace_particles

mace_particles/
├── pack.mcmeta
└── data/
    └── mizrak/
        └── functions/
            ├── main.mcfunction
            └── firlat.mcfunction

{
  "pack": {
    "pack_format": 48,
    "description": "Mace Patlama + Mızrak Fırlatma Sistemi"
  }
}

execute as @a[nbt={SelectedItem:{id:"minecraft:mace"}}] at @s if entity @e[type=!player,distance=..2] run particle minecraft:flash ~ ~1 ~
execute as @a[nbt={SelectedItem:{id:"minecraft:mace"}}] at @s run particle minecraft:lava ~ ~1 ~ 0.7 0.7 0.7 0.1 80
execute as @a[nbt={SelectedItem:{id:"minecraft:mace"}}] at @s run particle minecraft:campfire_signal_smoke ~ ~1 ~ 0.5 0.5 0.5 0.1 10
execute as @a[nbt={SelectedItem:{id:"minecraft:mace"}}] at @s run playsound minecraft:entity.generic.explode master @a ~ ~ ~ 1 1
execute as @a[nbt={SelectedItem:{id:"minecraft:mace"}}] at @s if entity @e[type=!player,distance=..2] run function mizrak:firlat

summon arrow ~ ~1 ~ {Motion:[0.8,0.2,0.0],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[-0.8,0.2,0.0],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[0.0,0.2,0.8],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[0.0,0.2,-0.8],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[0.6,0.4,0.6],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[-0.6,0.4,0.6],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[0.6,0.4,-0.6],pickup:0b,damage:8.0}
summon arrow ~ ~1 ~ {Motion:[-0.6,0.4,-0.6],pickup:0b,damage:8.0}
