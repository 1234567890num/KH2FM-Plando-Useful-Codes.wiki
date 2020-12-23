# Format

| Offset | Type  | Content                |
|-------:|-------|------------------------|
|      0 | Int   | Current HP             |
|      4 | Int   | Max HP                 |
|    180 | Int   | Current MP             |
|    184 | Int   | Max MP                 |
|    188 | Short | Strength               |
|    18A | Short | Magic                  |
|    18C | Short | Defense                |
|    18E | Short | AP                     |
|    1A8 | Byte  | Physical Damage        |
|    1A9 | Byte  | Fire Damage            |
|    1AA | Byte  | Blizzard Damage        |
|    1AB | Byte  | Thunder Damage         |
|    1AC | Byte  | Darkness Damage        |
|    1AD | Byte  | Light Damage           |
|    1AE | Byte  | Universal Damage       |
|    1BC | Float | Current MP Charge Time |
|    1C0 | Float | Max MP Charge Time     |

# Addresses

```
patch=1,EE,21C6C750,extended,XXXXXXXX //Slot 1
patch=1,EE,21C6C4E8,extended,XXXXXXXX //Slot 2
patch=1,EE,21C6C280,extended,XXXXXXXX //Slot 3
patch=1,EE,21C6C018,extended,XXXXXXXX //Slot 4
patch=1,EE,21C6BDB0,extended,XXXXXXXX //Slot 5
patch=1,EE,21C6BB48,extended,XXXXXXXX //Slot 6
patch=1,EE,21C6B8E0,extended,XXXXXXXX //Slot 7
patch=1,EE,21C6B678,extended,XXXXXXXX //Slot 8
patch=1,EE,21C6B410,extended,XXXXXXXX //Slot 9
patch=1,EE,21C6B1A8,extended,XXXXXXXX //Slot 10
patch=1,EE,21C6AF40,extended,XXXXXXXX //Slot 11
```

Notes:
- The game loads the characters in order of Sora -> party -> ally -> enemies.
- If Sora enters a battle in drive forms/summons, the taken party member won't be considered for slots until they return. This moves everyone else forward.
- This means that if you want to edit a boss' stats when fighting with a party, you might have to edit 3 slots (one for base/Limit, one for Valor/Wisdom, one for Master/Final/Summon).