# Normal Level

## Structure

| Offset | Type  | Content          |
|--------|-------|------------------|
| 0      | Int   | EXP to Level Up  |
| 4      | Byte  | Strength         |
| 5      | Byte  | Magic            |
| 6      | Byte  | Defense          |
| 7      | Byte  | AP               |
| 8      | Short | Sword Reward ID  |
| A      | Short | Shield Reward ID |
| C      | Short | Staff Reward ID  |
| E      | Short | Padding          |

## Explanation for Level's Stats

```
//AA: AP, BB: Defense, CC: Magic, DD: Strength
patch=1,EE,2XXXXXXX,extended,AABBCCDD
//AP gives 1.5x rounded down for Critical mode.
```

Notes:
- AP gives 1.5x rounded down for Critical mode.
- Stats here are not including the boosts and equipment bonuses.
- Stats here are the stats the character is supposed to have at that level and ignores the stats from all other levels.

For example:

```
patch=1,EE,21D0B6BC,extended,08162861
patch=1,EE,21D0B6CC,extended,01869284
```

These codes will give Sora base 97 Str, 40 Mag, 22 Def, 8 AP for Level 2 before changing them to 132 Str, 146 Mag, 134 Def, 1 AP for Level 3. The stats CAN decrease, so make sure to fill up every single level's stats.

## Addresses

Addresses shown below are for the start of the blocks for lv 1 (aka required EXP for lv2). Next level's blocks come immediately after.

```
patch=1,EE,21D0B6A8,extended,XXXXXXXX //Sora
patch=1,EE,21D0BCDC,extended,XXXXXXXX //Donald
patch=1,EE,21D0C310,extended,XXXXXXXX //Goofy
patch=1,EE,21D0C944,extended,XXXXXXXX //Mickey
patch=1,EE,21D0CF78,extended,XXXXXXXX //Auron
patch=1,EE,21D0D5AC,extended,XXXXXXXX //Mulan
patch=1,EE,21D0DBE0,extended,XXXXXXXX //Aladdin
patch=1,EE,21D0E214,extended,XXXXXXXX //Jack Sparrow
patch=1,EE,21D0E848,extended,XXXXXXXX //Beast
patch=1,EE,21D0EE7C,extended,XXXXXXXX //Jack Skellington
patch=1,EE,21D0F4B0,extended,XXXXXXXX //Simba
patch=1,EE,21D0FAE4,extended,XXXXXXXX //Tron
patch=1,EE,21D10118,extended,XXXXXXXX //Riku
```

Note: EXP required is cumulative. If it is less than the EXP required for previous level, you level up instantly. It is impossible to level down without codes.

## Addendum

A Python script to edit everyone's EXP requirements (not just Sora's) is included in the repository. Feel free to use it.

# Bonus Levels

## Structure

| Offset | Type  | Content        |
|--------|-------|----------------|
| 0      | Byte  | Fight ID       |
| 1      | Byte  | Character ID   |
| 2      | Byte  | HP             |
| 3      | Byte  | MP             |
| 4      | Byte  | Drive Gauge    |
| 5      | Byte  | Item Slot      |
| 6      | Byte  | Accessory Slot |
| 7      | Byte  | Armor Slot     |
| 8      | Short | Reward I ID    |
| A      | Short | Reward II ID   |
| C      | Int   | Padding        |

Notes:
- Don't input more than 2 bonuses from each block.
- Fight ID is different to Event ID.

## Character ID

| ID | Character        |
|----|------------------|
| 1  | Sora/Roxas       |
| 2  | Donald           |
| 3  | Goofy            |
| 4  | Mickey           |
| 5  | Auron            |
| 6  | Ping/Mulan       |
| 7  | Aladdin          |
| 8  | Jack Sparrow     |
| 9  | Beast            |
| A  | Jack Skellington |
| B  | Simba            |
| C  | Tron             |
| D  | Riku             |

## Fight ID

| ID | Fight |
|----| ----- |
| 00 | ??? |
| 01 | ??? |
| 02 | Possessor |
| 03 | Dark Thorn |
| 04 | Xaldin |
| 05 | Cerberus |
| 06 | Pete I |
| 07 | Hydra |
| 08 | Hades |
| 09 | Shan-Yu |
| 0A | Storm Rider |
| 0B | Atlantica |
| 0C | Beast |
| 0D | ??? |
| 0E | ??? |
| 0F | Bailey Nobodies |
| 10 | Boat Pete |
| 11 | Pete II |
| 12 | Prison Keeper |
| 13 | Oogie Boogie |
| 14 | The Experiment |
| 15 | Captain Barbossa |
| 16 | Grim Reaper II |
| 17 | Xigbar |
| 18 | Luxord |
| 19 | Saïx |
| 1A | Xemnas I |
| 1B | ??? |
| 1C | Demyx II |
| 1D | Scar |
| 1E | Groundshaker |
| 1F | Hostile Program |
| 20 | MCP |
| 21 | Twilight Thorn |
| 22 | Axel II |
| 23 | Sephiroth |
| 24 | ??? |
| 25 | Blizzard Lord & Volcanic Lord |
| 26 | Queen Minnie Escort |
| 27 | The Interceptor Barrels |
| 28 | Lock, Shock & Barrel |
| 29 | ??? |
| 2A | Abu Escort |
| 2B | Village Cave Heartless |
| 2C | ??? |
| 2D | Dataspace Monitors |
| 2E | Treasure Room Heartless |
| 2F | Genie Jafar |
| 30 | ??? |
| 31 | Hyenas I |
| 32 | Hyenas II |
| 33 | ??? |
| 34 | ??? |
| 35 | ??? |
| 36 | Station of Awakening Nobodies |
| 37 | ??? |
| 38 | Old Mansion Nobodies |
| 39 | Phil's Training |
| 3A | Demyx I |
| 3B | Grim Reaper I |
| 3C | 1000 Heartless |
| 3D | Solar Sailor Heartless |
| 3E | The Interceptor Pirates |
| 3F | Betwixt and Between Nobodies |
| 40 | Vexen AS |
| 41 | Lexaeus AS |
| 42 | Zexion AS |
| 43 | Marluxia AS |
| 44 | Larxene AS |
| 45 | Roxas |
| 46 | Lingering Will |
| 47 | Xemnas II |
| 48 | Transport to Remembrance Nobodies III |
| 49 | Axel I |

Notes:
- This is NOT the same as Event ID.
- Values above 0x49 and those with ??? in the table are all untested.