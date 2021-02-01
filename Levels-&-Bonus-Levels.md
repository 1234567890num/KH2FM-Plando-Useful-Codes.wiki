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

Addresses shown below are for the start of the blocks for Lv 1 (aka required EXP for lv2). Next level's blocks come immediately after.

| Address | Character        |
|---------|------------------|
| 1D0B6A8 | Sora             |
| 1D0BCDC | Donald           |
| 1D0C310 | Goofy            |
| 1D0C944 | Mickey           |
| 1D0CF78 | Auron            |
| 1D0D5AC | Mulan            |
| 1D0DBE0 | Aladdin          |
| 1D0E214 | Jack Sparrow     |
| 1D0E848 | Beast            |
| 1D0EE7C | Jack Skellington |
| 1D0F4B0 | Simba            |
| 1D0FAE4 | Tron             |
| 1D10118 | Riku             |

Note: EXP required is cumulative. If it is less than the EXP required for previous level, you level up instantly. It is impossible to level down without codes.

## Addendum

A Python script to edit everyone's EXP requirements (not just Sora's) can be found [here](https://gist.github.com/1234567890num/8994623bf72d09c9cbaad4a233ad0612). Feel free to use it.

# Bonus Levels

Begins at 1D10750 with 179 entries. Can be edited through GhosttheBoo's plandomizer tool, but here's the details. Note that we can leave some of those entries unused but we can't add any without causing offset issues.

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

| ID | Fight                                 |
|----|---------------------------------------|
| 02 | Possessor                             |
| 03 | Dark Thorn                            |
| 04 | Xaldin                                |
| 05 | Cerberus                              |
| 06 | Pete I                                |
| 07 | Hydra                                 |
| 08 | Hades                                 |
| 09 | Shan-Yu                               |
| 0A | Storm Rider                           |
| 0B | Atlantica                             |
| 0C | Beast                                 |
| 0F | Bailey Nobodies                       |
| 10 | Boat Pete                             |
| 11 | Pete II                               |
| 12 | Prison Keeper                         |
| 13 | Oogie Boogie                          |
| 14 | The Experiment                        |
| 15 | Captain Barbossa                      |
| 16 | Grim Reaper II                        |
| 17 | Xigbar                                |
| 18 | Luxord                                |
| 19 | Saïx                                  |
| 1A | Xemnas I                              |
| 1C | Demyx II                              |
| 1D | Scar                                  |
| 1E | Groundshaker                          |
| 1F | Hostile Program                       |
| 20 | MCP                                   |
| 21 | Twilight Thorn                        |
| 22 | Axel II                               |
| 23 | Sephiroth                             |
| 25 | Blizzard Lord & Volcanic Lord         |
| 26 | Queen Minnie Escort                   |
| 27 | The Interceptor Barrels               |
| 28 | Lock, Shock & Barrel                  |
| 2A | Abu Escort                            |
| 2B | Village Cave Heartless                |
| 2D | Dataspace Monitors                    |
| 2E | Treasure Room Heartless               |
| 2F | Genie Jafar                           |
| 31 | Hyenas I                              |
| 32 | Hyenas II                             |
| 36 | Station of Awakening Nobodies         |
| 38 | Old Mansion Nobodies                  |
| 39 | Phil's Training                       |
| 3A | Demyx I                               |
| 3B | Grim Reaper I                         |
| 3C | 1000 Heartless                        |
| 3D | Solar Sailor Heartless                |
| 3E | The Interceptor Pirates               |
| 3F | Betwixt and Between Nobodies          |
| 40 | Vexen AS                              |
| 41 | Lexaeus AS                            |
| 42 | Zexion AS                             |
| 43 | Marluxia AS                           |
| 44 | Larxene AS                            |
| 45 | Roxas                                 |
| 46 | Lingering Will                        |
| 47 | Xemnas II                             |
| 48 | Transport to Remembrance Nobodies III |
| 49 | Axel I                                |

Notes:
- This is NOT the same as Event ID.
- Values not listed above are all untested.

## Change an Event's Fight ID

```
patch=1,EE,E004RRWW,extended,0032BAE0 //Check for Room and World ID
patch=1,EE,E00300EE,extended,0032BAE6 //Check for Event ID
patch=1,EE,E0020000,extended,01D48DB8 //Check for Controllable Sora (ensure the MSN File is fully loaded)
patch=1,EE,604FA458,extended,000000XX //Insert New Fight ID Here
patch=1,EE,00000000,extended,0000000D //Constant (no need to mess with this)
```

Notes:
- Make sure to actually input the conditional IDs into the code above in addition to the new Fight ID.
- Bonus Level for a Fight ID will be given only once and only if you win (end with a slow-mo).