**Welcome to the *Configuration* wiki page**

## [Look here](https://raw.githubusercontent.com/SkytAsul/BeautyQuests/master/core/src/main/resources/config.yml) for the default *config.yml* file.

## Particles

Available **particle effects** are: _barrier, block_crack, block_dust, bubble_column_up, bubble_pop, cloud, crit, crit_magic, current_down, damage_indicator, dolphin, dragon_breath, drip_lava, drip_water, enchantment_table, end_rod, explosion_huge, explosion_large, explosion_normal, falling_dust, fireworks_spark, flame, footstep, heart, item_crack, item_take, lava, mob_appearance, nautilus, note, portal, redstone, slime, smoke_large, smoke_normal, snow_shovel, snowball, spell, spell_instant, spell_mob, spell_mob_ambient, spell_witch, spit, squid_ink, suspended, suspended_depth, sweep_attack, totem, town_aura, villager_angry, villager_happy, water_bubble, water_drop, water_splash, water_wake_

**Particle color** is red, green and blue values of the wanted color of the particles* (only for _reddust, mobSpellAmbient and mobSpell_)

*To create your **own colors**, use **[this](https://www.w3schools.com/colors/colors_picker.asp)** kind of website :

![](https://raw.githubusercontent.com/SkytAsul/BeautyQuests/files/media/gui-help/config12.png)

First, **[go the website](https://www.w3schools.com/colors/colors_picker.asp)**. **Choose a color** among those of the hexagon, and **copy the three values** of the "rgb" line **in the configuration file**.

## How to make an array ?

Arrays are always delimited by `[]`. If you want to build an empty array, just type `[]`. If you want an array with only one value, it's `[VALUE]`. And after, you just have to separate values by a comma, like this: `[1, 2, 3]`.