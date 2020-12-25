# Boosts

```
//AA: Defense, BB: Magic, CC: Power, DD: AP
patch=1,EE,2032E028,extended,AABBCCDD //Sora
patch=1,EE,2032E13C,extended,AABBCCDD //Donald
patch=1,EE,2032E250,extended,AABBCCDD //Goofy
patch=1,EE,2032E364,extended,AABBCCDD //Mickey
patch=1,EE,2032E478,extended,AABBCCDD //Auron
patch=1,EE,2032E58C,extended,AABBCCDD //Mulan
patch=1,EE,2032E6A0,extended,AABBCCDD //Aladdin
patch=1,EE,2032E7B4,extended,AABBCCDD //Jack Sparrow
patch=1,EE,2032E8C8,extended,AABBCCDD //Beast
patch=1,EE,2032E9DC,extended,AABBCCDD //Jack Skellington
patch=1,EE,2032EAF0,extended,AABBCCDD //Simba
patch=1,EE,2032EC04,extended,AABBCCDD //Tron
patch=1,EE,2032ED18,extended,AABBCCDD //Riku
```

Notes:
- Sora has a default AP Boost of 50 at Critical and 2 at other difficulties. The rest all are 0 by default.
- In normal play you can apply a max of 100 boosts of each stat to each character.

# Slots & Current Level

```
//AA: Item Slot, BB: Accessory Slot, CC: Armor Slot, DD: Level
patch=1,EE,2032E02F,extended,AABBCCDD //Sora
patch=1,EE,2032E143,extended,AABBCCDD //Donald
patch=1,EE,2032E257,extended,AABBCCDD //Goofy
patch=1,EE,2032E36B,extended,AABBCCDD //Mickey
patch=1,EE,2032E47F,extended,AABBCCDD //Auron
patch=1,EE,2032E593,extended,AABBCCDD //Mulan
patch=1,EE,2032E6A7,extended,AABBCCDD //Aladdin
patch=1,EE,2032E7BB,extended,AABBCCDD //Jack Sparrow
patch=1,EE,2032E8CF,extended,AABBCCDD //Beast
patch=1,EE,2032E9E3,extended,AABBCCDD //Jack Skellington
patch=1,EE,2032EAF7,extended,AABBCCDD //Simba
patch=1,EE,2032EC0B,extended,AABBCCDD //Tron
patch=1,EE,2032ED1F,extended,AABBCCDD //Riku
```

Notes:
- There's a maximum of 20 graphical slots before causing glitches and 28 graphical slots before crashing.
- There's also a maximum of 32 memory slots with item taking 2 memory slots (half of it being used for auto-reload). Each memory slots take 2 bytes and are written soon after the addresses for each character below. If you trawl through cheat engine, you can see what are equipped in those slots.
- Stats in levels might go down, but the levels themselves won't. So you can jack up the levels without worrying about it reverting. The reverse isn't true, though; it'll go up if you have too much EXP.

# Abilities

Each ability block is 2-byte long, with the next ability coming right after. If the ability is equipped, it has the value of 0x8000 added to it (i.e. Guard has id 0x0052 while unequipped and 0x8052 while equipped).

```
patch=1,EE,1032E074,extended,0000YXXX //Sora
patch=1,EE,1032E188,extended,0000YXXX //Donald
patch=1,EE,1032E29C,extended,0000YXXX //Goofy
patch=1,EE,1032E3B0,extended,0000YXXX //Mickey (Default Air Combo Plus and Scan)
patch=1,EE,1032E4C4,extended,0000YXXX //Auron
patch=1,EE,1032E5D8,extended,0000YXXX //Mulan
patch=1,EE,1032E6EC,extended,0000YXXX //Aladdin
patch=1,EE,1032E800,extended,0000YXXX //Jack Sparrow
patch=1,EE,1032E914,extended,0000YXXX //Beast
patch=1,EE,1032EA28,extended,0000YXXX //Jack Skellington
patch=1,EE,1032EB3C,extended,0000YXXX //Simba
patch=1,EE,1032EC50,extended,0000YXXX //Tron
patch=1,EE,1032ED64,extended,0000YXXX //Riku
```

Note: Make sure to have a maximum of 80 visible abilities per person (which includes abilities from weapons but not armors or accessories). Depending on how it works, GoA might break this.

# AI

```
patch=1,EE,0032E114,extended,000000XX //Sora
patch=1,EE,0032E228,extended,000000XX //Donald
patch=1,EE,0032E33C,extended,000000XX //Goofy
patch=1,EE,0032E450,extended,000000XX //Mickey
patch=1,EE,0032E564,extended,000000XX //Auron
patch=1,EE,0032E678,extended,000000XX //Mulan
patch=1,EE,0032E78C,extended,000000XX //Aladdin
patch=1,EE,0032E8A0,extended,000000XX //Jack Sparrow
patch=1,EE,0032E9B4,extended,000000XX //Beast
patch=1,EE,0032EAC8,extended,000000XX //Jack Skellington
patch=1,EE,0032EBDC,extended,000000XX //Simba
patch=1,EE,0032ECF0,extended,000000XX //Tron
patch=1,EE,0032ED64,extended,000000XX //Riku
```

| XX | Party Member's AI |
|----|-------------------|
| 00 | Technic Attack    |
| 01 | Target Attack     |
| 02 | Huddle Attack     |
| 03 | Party Attack      |
| 04 | Sora Attack       |
| 05 | Relentless Attack |

Note: Sora and Mickey's AI shouldn't affect anything. Ally Mickey AI should be completely separate.

# Starting Abilities

```
//Sora's Critical Starting Abilities
patch=1,EE,11D18DDC,extended,0000XXXX //Finishing Plus
patch=1,EE,11D18DDE,extended,0000XXXX //Reaction Boost
patch=1,EE,11D18DE0,extended,0000XXXX //MP Hastera
patch=1,EE,11D18DE2,extended,0000XXXX //No Experience
patch=1,EE,11D18DE4,extended,0000XXXX //Lucky Lucky
patch=1,EE,11D18DE6,extended,0000XXXX //Lucky Lucky
patch=1,EE,11D18DE8,extended,0000XXXX //Draw

//Donald's Starting Abilities
patch=1,EE,11D16EE0,extended,0000XXXX //Donald Thunder
patch=1,EE,11D16EE2,extended,0000XXXX //Donald Cure

//Goofy's Starting Abilities
patch=1,EE,11D16F62,extended,0000XXXX //Goofy Bash
patch=1,EE,11D16F64,extended,0000XXXX //Item Boost
```

# Settings

```
patch=1,EE,01F31D30,extended,000000XX //Field Camera (00 = Auto, 01 = Manual)
patch=1,EE,01F31D31,extended,000000XX //Right Stick (00 = Camera, 01 = Command Menu)
patch=1,EE,01F31D32,extended,000000XX //Camera Up/Down (00 = Original, 01 = Reverse)
patch=1,EE,01F31D33,extended,000000XX //Camera Left/Right (00 = Original, 01 = Reverse)
patch=1,EE,01F31D34,extended,000000XX //Summon Effects (00 = Auto, 01 = Full, 02 = None)
patch=1,EE,01F31D35,extended,000000XX //Navigational Effects (00 = ON, 01 = OFF)
patch=1,EE,01F31D36,extended,000000XX //Vibration (00 = ON, 01 = OFF)
patch=1,EE,01F31D37,extended,000000XX //Sound (00 = Stereo, 01 = Pro Logic II, 02 = Mono)
patch=1,EE,01F31D38,extended,000000XX //Command Menu (00 = KH II, 01 = KH)
patch=1,EE,0032DFC8,extended,000000XX //Difficulty (00 = Beginner, 01 = Standard, 02 = Proud, 03 = Critical)
```

Note: Can't set Manual Field Camera and Command Menu Right Stick simultaneously.

# Others

```
patch=1,EE,2032DF70,extended,XXXXXXXX //Current Munny
patch=1,EE,2032F210,extended,XXXXXXXX //Current EXP (for everyone)
patch=1,EE,2032DF74,extended,XXXXXXXX //Current Playtime in frames (60 frames per second)

//# of Times Saved by Mickey
patch=1,EE,1032F8E0,extended,0000MMMM //Mickey points
patch=1,EE,1032F8E2,extended,0000MMMM //Shown in final end screen
```