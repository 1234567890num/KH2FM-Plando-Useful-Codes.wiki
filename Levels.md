Each character's level has 16 (0x10) bytes. Bytes 00-03 are the EXP required to level up (cumulative). Bytes 04-07 are stats at that particular level. Bytes 08-09, 0A-0B, and 0C-0D are rewards for sword, shield, and staff respectively.

# Explanation for Level's Stats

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

# Addresses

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

# Addendum

A Python script to edit everyone's EXP requirements (not just Sora's) is included in the repository. Feel free to use it.