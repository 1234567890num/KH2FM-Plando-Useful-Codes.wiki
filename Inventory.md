Each byte below contains how many of the given item the player has in their inventory. Potentially useful for creating conditionals based on the player having certain items.

Notes:
- NULLs may or may not be used by the game in some way.
- Addresses given are ready to be plugged into codes. Use 8-bit (1-byte) Write Commands (preferably inside conditionals) to alter.

```
2032F0XX

B0: Potion
B1: Hi-Potion
B2: Ether
B3: Elixir
B4: Mega-Potion
B5: Mega-Ether
B6: Mega-Elixir
B7: Ability Ring
B8: Engineer Ring
B9: Technician Ring
BA: Expert Ring
BB: Sardonyx Ring
BC: Tourmaline Ring
BD: Aquamarine Ring
BE: Garnet Ring
BF: Diamond Ring
C0: Silver Ring
C1: Gold Ring
C2: Platinum Ring
C3: Mythril Ring
C4: Fire
C5: Blizzard
C6: Thunder
C7: Cure
C8: Torn Page
C9: NULL
CA: Orichalcum Ring
CB: Master Ring
CC: Moon Amulet
CD: NULL
CE: Star Charm
CF: Skill Ring
D0: Skillful Ring
D1: Kingdom Key
D2: Oathkeeper
D3: Oblivion
D4: Detection Saber
D5: Frontier of Ultima
D6: Soldier Earring
D7: Fencer Earring
D8: Mage Earring
D9: Knight's Shield
DA: Detection Shield
DB: Test the King
DC: Slayer Earring
DD: Cosmic Ring
DE: Battlefields of War (Auron's Weapon)
DF: Sword of the Ancestors (Mulan's Weapon)
E0: Medal
E1: Cosmic Arts
E2: Shadow Archive
E3: Beast's Claw (Beast's Weapon)
E4: Bone Fist (Jack's Weapon)
E5: Proud Fang (Simba's Weapon)
E6: Skill and Crossbones (Worse Jack's Weapon)
E7: Shadow Archive+
E8: Lucky Ring
E9: Full Bloom
EA: Draw Ring
EB: Full Bloom+
EC: Elven Bandana
ED: Divine Bandana
EE: Power Band
EF: <Antiform Dummy> DO NOT TOUCH
F0: Scimitar (Aladdin's Weapon)
F1: Way to the Dawn (Riku's Weapon)
F2: Identity Disk (Tron's Weapon)
F3: Mage's Staff
F4: NULL
F5: NULL
F6: Buster Band
F7: Protect Belt
F8: >ID Not Found< (Partner Weapon, Not the Keyblade)
F9: >ID Not Found< (Keyblade)
FA: Gaia Belt
FB: NULL
FC: NULL
FD: NULL
FE: NULL
FF: Magnet

2032F1XX

00: Reflect
01: Cosmic Belt
02: Shock Charm
03: Shock Charm+
04: Grand Ribbon
05: NULL
06: NULL
07: Fire Bangle
08: Fira Bangle
09: Firaga Bangle
0A: Firagun Bangle
0B: NULL
0C: Blizzard Armlet
0D: Blizzara Armlet
0E: Blizzaga Armlet
0F: Blizzagun Armlet
10: NULL
11: Tent
12: Thunder Trinket
13: Thundara Trinket
14: Thundaga Trinket
15: Thundagun Trinket
16: Adamant Shield
17: Chain Gear
18: Ogre Shield
19: Falling Star
1A: Dreamcloud
1B: Knight Defender
1C: Genji Shield
1D: Akashic Record
1E: Nobody Guard
1F: Hammer Staff
20: Victory Bell
21: Meteor Staff
22: Comet Staff
23: Lord's Broom
24: Wisdom Wand
25: Rising Dragon
26: Nobody Lance
27: Shaman's Relic
28: NULL
29: Shadow Anklet
2A: Staff of Detection
2B: Dark Anklet
2C: Midnight Anklet
2D: Chaos Anklet
2E: NULL
2F: Abas Chain
30: Aegis Chain
31: Acrisius
32: Ribbon
33: Champion Belt
34: Petite Ribbon
35: Acrisius+
36: Cosmic Chain
37: NULL
38: NULL
39: NULL
3A: NULL
3B: NULL
3C: NULL
3D: NULL
3E: NULL
3F: Blazing Shard
40: Blazing Stone
41: Blazing Gem
42: Blazing Crystal
43: NULL
44: NULL
45: NULL
46: NULL
47: Lightning Shard
48: Lightning Stone
49: Lightning Gem
4A: Lightning Crystal
4B: Power Shard
4C: Power Stone
4D: Power Gem
4E: Power Crystal
4F: Lucid Shard
50: Lucid Stone
51: Lucid Gem
52: Lucid Crystal
53: Dense Shard
54: Dense Stone
55: Dense Gem
56: Dense Crystal
57: Twilight Shard
58: Twilight Stone
59: Twilight Gem
5A: Twilight Crystal
5B: Mythril Shard
5C: Mythril Stone
5D: Mythril Gem
5E: Mythril Crystal
5F: Bright Shard
60: Bright Stone
61: Bright Gem
62: Bright Crystal
63: Energy Shard
64: Energy Stone
65: Energy Gem
66: Energy Crystal
67: Serenity Shard
68: Serenity Stone
69: Serenity Gem
6A: Serenity Crystal
6B: Orichalcum+
6C: Munny Pouch (Olette)
6D: Crystal Orb
6E: Seifer's Trophy
6F: Tournament Poster
70: Poster
71: Letter
72: Namine's Sketches
73: Membership Card
74: Olympus Stone
75: Auron's Statue
76: Cursed Medallion
77: Present
78: Decoy Presents
79: Ice Cream
7A: Picture
7B: Orichalcum
7C: Frost Shard
7D: Frost Stone
7E: Frost Gem
7F: Frost Crystal
80: Mega-Recipe
81: NULL
82: Star Recipe
83: Recovery Recipe
84: Skill Recipe
85: Guard Recipe
86: >Dummy 06<
87: >Dummy 07<
88: >Dummy 08<
89: >Dummy 09<
8A: >Dummy 10<
8B: >Dummy 11<
BC: >Dummy 12<
8D: >Dummy 13<
8E: >Dummy 14<
8F: >Dummy 15<
90: >Dummy 16<
91: Road to Discovery
92: Strength Beyond Strength
93: Book of Shadows
94: Drive Recovery
95: High Drive Recovery
96: Power Boost
97: Magic Boost
98: Defense Boost
99: AP Boost
9A: Dark Shard
9B: Dark Stone
9C: Dark Gem
9D: Dark Crystal
9E: Cloaked Thunder
9F: Eternal Blossom
A0: Rare Document
A1: >Dummy 23<
A2: >Dummy 24<
A3: >Dummy 25<
A4: >Dummy 26<
A5: >Dummy 27<
A6: Style Recipe
A7: Moon Recipe
A8: Queen Recipe
A9: King Recipe
AA: Ultimate Recipe
AB: Star Seeker
AC: Hidden Dragon
AD: Save the Queen
AE: Save the King
AF: Hero's Crest
B0: Monochrome
B1: Follow the Wind
B2: Circle of Life
B3: Photon Debugger
B4: Gull Wing
B5: Rumbling Rose
B6: Guardian Soul
B7: Wishing Lamp
B8: Decisive Pumpkin
B9: Sleeping Lion
BA: Sweet Memories
BB: Mysterious Abyss
BC: Fatal Crest
BD: Bond of Flame
BE: Fenrir
BF: Ultima Weapon
C0: NULL
C1: NULL
C2: Save the Queen+
C3: Save the King+
C4: Promise Charm
C5: Munny Pouch (Mickey)
C6: Hades Cup Trophy
C7: "The Struggle" Trophy
C8: Two Become One
C9: Winner's Proof
CA: Centurion
CB: Centurion+
CC: Plain Mushroom
CD: Plain Mushroom+
CE: Precious Mushroom
CF: Precious Mushroom+
D0: Premium Mushroom
D1: Frozen Pride
D2: Frozen Pride+
D3: Joyous Mushroom
D4: Joyous Mushroom+
D5: Majestic Mushroom
D6: Majestic Mushroom+
D7: Ultimate Mushroom
D8: Remembrance Shard
D9: Remembrance Stone
DA: Remembrance Gem
DB: Remembrance Crystal
DC: Tranquility Shard
DD: Tranquility Stone
DE: Tranquility Gem
DF: Tranquility Crystal
E0: Lost Illusion
E1: Manifest Illusion
E2: Proof of Connection
E3: Proof of Nonexistence
E4: Proof of Peace
E5: Executive's Ring
E6: Shaman's Relic+
E7: Akashic Record+
E8: NULL
E9: NULL
EA: NULL
EB: NULL
EC: NULL
ED: NULL
EE: NULL
EF: NULL
F0: Ukulele/Baseball Charm/Non-limit Forms (Bitmask)
F1: NULL
F2: NULL
F3: NULL
F4: Lamp/Feather Charm (Bitmask)
F5: NULL
F6: NULL
F7: NULL
F8: NULL
F9: NULL
FA: Limit Form (Bitmask)
FB: NULL
FC: NULL
FD: NULL
FE: NULL
FF: NULL
```

Bitmasks work by toggling states based on what Bits inside a Byte are 1s and which are 0s. Add the digits (all in hexadecimal) to get desired items.

```
For the F0 bitmask:
+1:	Ukulele Charm
+2:	Valor Form
+4:	Wisdom Form
+8:	Baseball Charm
+10:	Final Form
+20:	Anti Form (it doesn't actually work without some other code AFAIK but it will add it to the inventory and your Drive list)
+40:	Master Form
+80:	NULL

For the F4 bitmask:
+1:	NULL
+2:	NULL
+4:	NULL
+8:	NULL
+10:	Lamp Charm
+20:	Feather Charm
+40:	NULL
+80:	NULL

For the FA bitmask:
+1:	NULL
+2:	NULL
+4:	NULL
+8:	Limit Form
+10:	NULL
+20:	NULL
+40:	NULL
+80:	NULL
```