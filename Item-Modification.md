# Format

| Offset | Type  | Content             |
|-------:|-------|---------------------|
|      0 | Short | Item ID             |
|      2 | Byte  | Item Category       |
|      3 | Byte  | Special Property?   |
|      4 | Byte  | Type-Specific?      |
|      5 | Byte  | Material Rank       |
|      6 | Byte  | Status ID           |
|      7 | Byte  | AP Cost             |
|      8 | Short | Name Text ID        |
|      A | Short | Description Text ID |
|      C | Short | Shop Buy Price      |
|      E | Short | Shop Sell Price     |
|     10 | Short | Action ID           |
|     12 | Short | Inventory Slot?     |
|     14 | Short | Image ID            |
|     16 | Byte  | ???                 |
|     17 | Byte  | Icon ID             |

Notes:
- See [Item & Ability ID](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Item-&-Ability-ID) for the addresses of each item's block.
- Status ID deal with the stat boosts from equipping items. It's faster to use the plandomizer tool to edit them.
- An AP Cost of 0 prevents equip toggle of that ability.
- Only [Main Game Texts ID](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Main-Game-Texts-ID) work for the name and description texts. Texts specific to each world won't work.
- You can add 0x8000 to the text ID and it still seem to work fine.
- Action ID are used by battle items and forms. These can be used to change what's displayed in the command menu (see [Command Menu Modification](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Command-Menu-Modification) for details).
- The item's prices are also listed in [Shop Offers & Prices](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Shop-Offers-&-Prices).

# Special Property (WIP)

| Value | Property         |
|:-----:|------------------|
|   00  | Normal           |
|   01  | Max amount of 1  |
|   02  | Affect everyone? |

Note: Value above 2 are untested but doesn't appear in the game.

# Type-Specific (WIP)

- Consumable: Percentage of HP/MP restored.
- Boost: Amount of stat boosted.
- Key Item: Always 0.
- Report: Report number?
- Material: Order of appearance in synth menu?
- Magic: Type of magic in customization menu.
- Weapons, Armor and Accessory: Another ID?
- Map: World ID?
- Ability: Order of appearance in ability menu?

# Image ID

Italicized entries are added by GoA and are not in vanilla.

| ID   | Image                 |
|------|-----------------------|
| 0000 | *Default*             |
| 0001 | Potion                |
| 0002 | Hi-Potion             |
| 0003 | Mega-Potion           |
| 0004 | Ether                 |
| 0006 | Mega-Ether            |
| 0007 | Elixir                |
| 0008 | Megalixir             |
| 0009 | Drive Recovery        |
| 000A | High Drive Recovery   |
| 000B | Map                   |
| 000C | *Action Ability*      |
| 000D | *Growth Ability*      |
| 000E | *Support Ability*     |
| 000F | *DUMMY 23 (HP Up)*    |
| 0010 | *DUMMY 24 (MP Up)*    |
| 0011 | *DUMMY 25 (Drive Up)* |
| 0012 | *DUMMY 26 (Armor Up)* |
| 0013 | *DUMMY 27 (Acc Up)*   |
| 0014 | *DUMMY 16 (Item Up)*  |
| 0015 | Torn Pages            |
| 0021 | Tent                  |
| 0022 | Power Boost           |
| 0023 | Magic Boost           |
| 0024 | Defense Boost         |
| 0025 | AP Boost              |
| 002B | Kingdom Key           |
| 002C | Oathkeeper            |
| 002D | Oblivion              |
| 002E | Star Seeker           |
| 002F | Hidden Dragon         |
| 0030 | Hero's Crest          |
| 0031 | Monochrome            |
| 0032 | Follow the Wind       |
| 0033 | Circle of Life        |
| 0034 | Photon Debugger       |
| 0035 | Gull Wing             |
| 0036 | Rumbling Rose         |
| 0037 | Guardian Soul         |
| 0038 | Wishing Lamp          |
| 0039 | Decisive Pumpkin      |
| 003A | Sleeping Lion         |
| 003B | Sweet Memories        |
| 003C | Mysterious Abyss      |
| 003D | Fatal Crest           |
| 003E | Bond of Flame         |
| 003F | Fenrir                |
| 0040 | Ultima Weapon         |
| 0041 | Struggle Hammer       |
| 0042 | Struggle Wand         |
| 0043 | Struggle Sword        |
| 0044 | Mage's Staff          |
| 0045 | Hammer Staff          |
| 0046 | Victory Bell          |
| 0047 | Meteor Staff          |
| 0048 | Comet Staff           |
| 0049 | Lord's Broom          |
| 004A | Wisdom Wand           |
| 004B | Rising Dragon         |
| 004C | Nobody Lance          |
| 004D | Shaman's Relic        |
| 004E | Save the Queen        |
| 0050 | Knight's Shield       |
| 0051 | Adamant Shield        |
| 0052 | Chain Gear            |
| 0053 | Ogre Shield           |
| 0054 | Falling Star          |
| 0055 | Dreamcloud            |
| 0056 | Knight Defender       |
| 0057 | Genji Shield          |
| 0058 | Akashic Record        |
| 0059 | Nobody Guard          |
| 005A | Save the King         |
| 005C | Scimitar              |
| 005D | Battlefields of War   |
| 005E | Sword of the Ancestor |
| 005F | Identity Disk         |
| 0060 | Skill and Crossbones  |
| 0061 | Way to the Dawn       |
| 0062 | Beast's Claw          |
| 0063 | Bone Fist             |
| 0064 | Proud Fang            |
| 0065 | Elven Bandanna        |
| 0066 | Divine Bandanna       |
| 0067 | Power Band            |
| 0068 | Buster Band           |
| 0069 | Protect Belt          |
| 006A | Gaia Belt             |
| 006B | Cosmic Belt           |
| 0071 | Fire Bangle           |
| 0072 | Fira Bangle           |
| 0073 | Firaga Bangle         |
| 0074 | Firagun Bangle        |
| 0076 | Blizzard Armlet       |
| 0077 | Blizzara Armlet       |
| 0078 | Blizzaga Armlet       |
| 0079 | Blizzagun Armlet      |
| 007B | Thunder Trinket       |
| 007C | Thundara Trinket      |
| 007D | Thundaga Trinket      |
| 007E | Thundagun Trinket     |
| 0080 | Shadow Anklet         |
| 0081 | Dark Anklet           |
| 0082 | Midnight Anklet       |
| 0083 | Chaos Anklet          |
| 0085 | Abas Chain            |
| 0086 | Aegin Chain           |
| 0087 | Acrisius              |
| 0088 | Ribbon                |
| 0089 | Champion Belt         |
| 008A | Petite Ribbon         |
| 008B | Acrisius+             |
| 008C | Cosmic Chain          |
| 0095 | Ability Ring          |
| 0096 | Engineer's Ring       |
| 0097 | Technician's Ring     |
| 0098 | Expert's Ring         |
| 0099 | Sardonyx Ring         |
| 009A | Tourmaline Ring       |
| 009B | Aquamarine Ring       |
| 009C | Garnet Ring           |
| 009D | Diamond Ring          |
| 009E | Silver Ring           |
| 009F | Gold Ring             |
| 00A0 | Platinum Ring         |
| 00A1 | Mythril Ring          |
| 00A2 | Orichalcum Ring       |
| 00A3 | Master's Ring         |
| 00A4 | Moon Amulet           |
| 00A5 | Star Charm            |
| 00A6 | Skill Ring            |
| 00A7 | Skillful Ring         |
| 00A8 | Soldier Earring       |
| 00A9 | Fencer Earring        |
| 00AA | Mage Earring          |
| 00AB | Slayer Earring        |
| 00AC | Cosmic Ring           |
| 00AD | Medal                 |
| 00AE | Cosmic Arts           |
| 00B1 | Lucky Ring            |
| 00B3 | Draw Ring             |
| 00B5 | Dark Shard            |
| 00B6 | Dark Stone            |
| 00B7 | Dark Gem              |
| 00B8 | Dark Crystal          |
| 00B9 | Blazing Shard         |
| 00BA | Blazing Stone         |
| 00BB | Blazing Gem           |
| 00BC | Blazing Crystal       |
| 00BD | Frost Shard           |
| 00BE | Frost Stone           |
| 00BF | Frost Gem             |
| 00C0 | Frost Crystal         |
| 00C1 | Lightning Shard       |
| 00C2 | Lightning Stone       |
| 00C3 | Lightning Gem         |
| 00C4 | Lightning Crystal     |
| 00C5 | Power Shard           |
| 00C6 | Power Stone           |
| 00C7 | Power Gem             |
| 00C8 | Power Crystal         |
| 00C9 | Lucid Shard           |
| 00CA | Lucid Stone           |
| 00CB | Lucid Gem             |
| 00CC | Lucid Crystal         |
| 00CD | Dense Shard           |
| 00CE | Dense Stone           |
| 00CF | Dense Gem             |
| 00D0 | Dense Crystal         |
| 00D1 | Twilight Shard        |
| 00D2 | Twilight Stone        |
| 00D3 | Twilight Gem          |
| 00D4 | Twilight Crystal      |
| 00D5 | Mythril Shard         |
| 00D6 | Mythril Stone         |
| 00D7 | Mythril Gem           |
| 00D8 | Mythril Crystal       |
| 00D9 | Bright Shard          |
| 00DA | Bright Stone          |
| 00DB | Bright Gem            |
| 00DC | Bright Crystal        |
| 00DD | Lamp Charm            |
| 00DE | Ukulele Charm         |
| 00DF | Feather Charm         |
| 00E0 | Baseball Charm        |
| 00E1 | Munny Pouch           |
| 00E2 | Crystal Orb           |
| 00E3 | Struggle Trophy       |
| 00E4 | Tournament Poster     |
| 00E5 | Poster                |
| 00E6 | Letter                |
| 00E7 | Naminé´s Sketches     |
| 00E8 | Membership Card       |
| 00E9 | Olympus Stone         |
| 00EA | Auron's Statue        |
| 00EB | Cursed Medallion      |
| 00EC | Present               |
| 00ED | Decoy Presents        |
| 00EE | Ice Cream             |
| 00EF | Picture               |
| 00F1 | Report                |
| 00F2 | Promise Charm         |
| 00F3 | Recipe                |
| 00F4 | Hades Cup Trophy      |
| 010A | Valor Form            |
| 010B | Wisdom Form           |
| 010C | Master Form           |
| 010D | *Final Form*          |
| 010E | Magic                 |
| 010F | *Anti Form*           |
| 0110 | Energy Shard          |
| 0111 | Energy Stone          |
| 0112 | Energy Gem            |
| 0113 | Energy Crystal        |
| 0114 | Serenity Shard        |
| 0115 | Serenity Stone        |
| 0116 | Serenity Gem          |
| 0117 | Serenity Crystal      |
| 0118 | Orichalcum            |
| 0119 | Orichalcum+           |
| 0129 | *Detection Saber*     |
| 012A | *Frontier of Ultima*  |
| 012B | *FAKE*                |
| 012C | Two Become One        |
| 012D | Winner's Proof        |
| 012E | Save the Queen+       |
| 012F | Centurion             |
| 0130 | Centurion+            |
| 0131 | Plain Mushroom        |
| 0132 | Plain Mushroom+       |
| 0133 | Precious Mushroom     |
| 0134 | Precious Mushroom+    |
| 0135 | Premium Mushroom      |
| 0136 | Save the King+        |
| 0137 | Frozen Pride          |
| 0138 | Frozen Pride+         |
| 0139 | Joyous Mushroom       |
| 013A | Joyous Mushroom+      |
| 013B | Majestic Mushroom     |
| 013C | Majestic Mushroom+    |
| 013D | Ultimate Mushroom     |
| 013E | Shaman's Relic+       |
| 013F | Akashic Record+       |
| 0140 | Limit Form            |
| 0141 | Proof of Connection   |
| 0142 | Proof of Nonexistence |
| 0143 | Proof of Peace        |
| 0144 | *Fire*                |
| 0145 | *Blizzard*            |
| 0146 | *Thunder*             |
| 0147 | *Cure*                |
| 0148 | *Magnet*              |
| 0149 | *Reflect*             |
| 014A | Shock Charm           |
| 014B | Shock Charm+          |
| 014C | Grand Ribbon          |
| 0154 | Shadow Archive        |
| 0155 | Shadow Archive+       |
| 0156 | Full Bloom            |
| 0157 | Full Bloom+           |
| 0158 | Executive's Ring      |
| 015E | Remembrance Shard     |
| 015F | Remembrance Stone     |
| 0160 | Remembrance Gem       |
| 0161 | Remembrance Crystal   |
| 0162 | Tranquility Shard     |
| 0163 | Tranquility Stone     |
| 0164 | Tranquility Gem       |
| 0165 | Tranquility Crystal   |
| 0166 | Manifest Illusion     |
| 0167 | Lost Illusion         |

Note: Values not listed are either unused duplicate addresses or glitchy images.

# Icon ID

| ID | PS2 Icon              |
|----|-----------------------|
| 00 | item-consumable       |
| 01 | item-tent             |
| 02 | item-key              |
| 03 | ability-unequip       |
| 04 | weapon-keyblade       |
| 05 | weapon-staff          |
| 06 | weapon-shield         |
| 07 | armor                 |
| 08 | magic                 |
| 09 | material              |
| 0A | exclamation-mark      |
| 0B | question-mark         |
| 0C | auto-equip            |
| 0D | ability-equip         |
| 0E | weapon-keyblade-equip |
| 0F | weapon-staff-equip    |
| 10 | weapon-shield-equip   |
| 11 | accessory             |
| 12 | magic-nocharge        |
| 13 | party                 |
| 14 | button-select         |
| 15 | button-start          |
| 16 | button-dpad           |
| 17 | tranquil              |
| 18 | remembrance           |
| 19 | form                  |
| 1A | ai-mode-frequent      |
| 1B | ai-mode-moderate      |
| 1C | ai-mode-rare          |
| 1D | ai-settings           |
| 1E | button-r1             |
| 1F | button-r2             |
| 20 | button-l1             |
| 21 | button-l2             |
| 22 | button-triangle       |
| 23 | button-cross          |
| 24 | button-square         |
| 25 | button-circle         |
| 26 | gem-dark              |
| 27 | gem-blazing           |
| 28 | gem-frost             |
| 29 | gem-lightning         |
| 2A | gem-power             |
| 2B | gem-lucid             |
| 2C | gem-dense             |
| 2D | gem-twilight          |
| 2E | gem-mythril           |
| 2F | gem-bright            |
| 30 | gem-energy            |
| 31 | gem-serenity          |
| 32 | gem-orichalcum        |
| 33 | rank-s                |
| 34 | rank-a                |
| 35 | rank-b                |
| 36 | rank-c                |
| 37 | gumi-brush            |
| 38 | gumi-blueprint        |
| 39 | gumi-ship             |
| 3A | gumi-block            |
| 3B | gumi-gear             |

![](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/blob/main/KH2FM%20Icons.png)

![](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/blob/main/KH2FM%20Icons%20PC.png)