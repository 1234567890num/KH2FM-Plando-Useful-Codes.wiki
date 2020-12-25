# Format

| Offset | Type  | Content             |
|-------:|-------|---------------------|
|      0 | Short | Item ID             |
|      2 | Byte  | Item Category       |
|      3 | Byte  | Special Property    |
|      4 | Byte  | Type-Specific       |
|      5 | Byte  | Material Rank       |
|      6 | Short | Status ID           |
|      8 | Short | Name Text ID        |
|      A | Short | Description Text ID |
|      C | Short | Shop Buy Price      |
|      E | Short | Shop Sell Price     |
|     10 | Short | Action ID           |
|     12 | Short | Inventory Slot      |
|     14 | Short | Image ID            |
|     16 | Byte  | ???                 |
|     17 | Byte  | Icon ID             |

Notes:
- See [Item & Ability ID](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Item-&-Ability-ID) for the addresses of each item's block.
- Only [Main Game Texts ID](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Main-Game-Texts-ID) work for the name and description texts.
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

# Icon ID

| ID | Icon                            |
|----|---------------------------------|
| 00 | Battle Consumable               |
| 01 | Menu Consumable                 |
| 02 | Key Item                        |
| 03 | Unequipped Ability              |
| 04 | Keyblade                        |
| 05 | Staff                           |
| 06 | Shield                          |
| 07 | Armor                           |
| 08 | Magic                           |
| 09 | Synthesis Material              |
| 0A | ! (Exclamation Mark)            |
| 0B | ? (Question Mark)               |
| 0C | Battle Consumable (Auto Reload) |
| 0D | Equipped Ability                |
| 0E | Sparkling Keyblade              |
| 0F | Sparkling Staff                 |
| 10 | Sparkling Shield                |
| 11 | Accessory                       |
| 12 | Magic (No MP Recharge)          |
| 13 | Mickey Logo (Ally Weapon)       |
| 14 | Select                          |
| 15 | Start                           |
| 16 | D-Pad                           |
| 17 | Tranquil Synthesis Material     |
| 18 | Remembrance Synthesis Material  |
| 19 | Star (Drive Forms)              |
| 1A | ↑ (Up Arrow) (Free)             |
| 1B | ← (Left Arrow) (Well-Balanced)  |
| 1C | ↓ (Down Arrow) (Rare)           |
| 1D | Heart (Party AI)                |
| 1E | R1                              |
| 1F | R2                              |
| 20 | L1                              |
| 21 | L2                              |
| 22 | △ (Triangle)                    |
| 23 | ✕ (Cross)                       |
| 24 | ▢ (Square)                      |
| 25 | ◯ (Circle)                      |
| 26 | Dark Synth Material             |
| 27 | Blazing Synth Material          |
| 28 | Frost Synth Material            |
| 29 | Lightning Synth Material        |
| 2A | Power Synth Material            |
| 2B | Lucid Synth Material            |
| 2C | Dense Synth Material            |
| 2D | Twilight Synth Material         |
| 2E | Mythril Synth Material          |
| 2F | Bright Synth Material           |
| 30 | Energy Synth Material           |
| 31 | Serenity Synth Material         |
| 32 | Orichalcum Synth Material       |
| 33 | S Synth Rank                    |
| 34 | A Synth Rank                    |
| 35 | B Synth Rank                    |
| 36 | C Synth Rank                    |
| 37 | Paintbrush (Gummi Skins)        |
| 38 | Green Page (Gummi Ability)      |
| 39 | Rocket (Gummi Model)            |
| 3A | Cube (Gummi Part)               |
| 3B | Gear (Gummi Cost Limit Upgrade) |

Note: The rest are either glitchy or has no icon.