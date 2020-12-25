# Format

| Offset | Type  | Content             |
|-------:|-------|---------------------|
|      0 | Short | Item ID             |
|      2 | Byte  | Item Category       |
|      3 | Byte  | ???                 |
|      4 | Byte  | ???                 |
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

Note:
- See "Shop Offers & Prices" for list of addresses on Shop Buy & Sell Price.
- See "Command Menu Modifier" for more details on Action ID.

# Weapon Addresses

```
21CDE5CC - Kingdom Key
21CDE5E4 - Oathkeeper
21CDE5FC - Oblivion
21CDE614 - Starseeker
21CDE62C - Hidden Dragon
21CDE644 - Hero's Crest
21CDE65C - Monochrome
21CDE674 - Follow the Wind
21CDE68C - Circle of Life
21CDE6A4 - Photon Debugger
21CDE6BC - Gull Wing
21CDE6D4 - Rumbling Rose
21CDE6EC - Guardian Soul
21CDE704 - Wishing Lamp
21CDE71C - DEcisive Pumpkin
21CDE734 - Sweet memories
21CDE74C - Mysterious Abyss
21CDE764 - Sleepiong Lion
21CDE77C - Bond of Flame
21CDE794 - Two Vecome One
21CDE7AC - Fatal Crest
21CDE7C4 - Fenrir
21CDE7DC - Ultima Weapon
21CDE7F4 - Winner's Proof
21CDE80C - Struggle Sword
21CDE824 - Struggle Wand
21CDE83C - Struggle Hammer
21CDE854 - Detection Sabre
21CDE86C - Edge of Ultima
21CDE884 - Antiform Dummy
21CDED1C - Fake
```

# Armor/Accessories Description Addresses:

```
21CDDA66 - Elven Bandanna
21CDDA7E - Divine Bandanna
21CDDA96 - Protect Belt
21CDDAAE - Gaia Belt
21CDDAC6 - Power Band
21CDDADE - Buster Band
21CDDAF6 - Cosmic Belt
21CDDB0E - Fire Bangle
21CDDB26 - Fira Bangle
21CDDB3E - Firaga Bangle
21CDDB56 - Firagun Bangle
21CDDB6E - Blizzard Armlet
21CDDB86 - Blizzara Armlet
21CDDB9E - Blizzaga Armlet
21CDDBB6 - Blizzagun Armlet
21CDDBCE - Thunder Trinket
21CDDBE6 - Thundara Trinket
21CDDBFE - Thundaga Trinket
21CDDC16 - Thundagun Trinket
21CDDC2E - Shock Charm
21CDDC46 - Shock Charm+
21CDDC5E - Shadow Anklet
21CDDC76 - Dark Anklet
21CDDC8E - Midnight Anklet
21CDDCA6 - Chaos Anklet
21CDDCBE - Champion Belt
21CDDCD6 - Abas Chain
21CDDCEE - Aegis Chain
21CDDD06 - Acrisius
21CDDD1E - Acrisius+
21CDDD36 - Cosmic Chain
21CDDD4E - Petite Ribbon
21CDDD66 - Ribbon
21CDDD7E - Grand Ribbon

21CDDD96 - Ability Ring
21CDDDAE - Engineer's Ring
21CDDDC6 - Technichian's Ring
21CDDDDE - Skill Ring
21CDDDF6 - Skillfull Ring
21CDDE0E - Expert's Ring
21CDDE26 - Master's Ring
21CDDE3E - Cosmic Ring
21CDDE56 - Exeutive Ring
21CDDE6E - Sardonyx Ring
21CDDE86 - Tourmaline Ring
21CDDE9E - Aquamarine Ring
21CDDEB6 - Garnet Ring
21CDDECE - Diamond Ring
21CDDEE6 - Silver Ring
21CDDEFE - Gold Ring
21CDDF16 - Platinum Ring
21CDDF2E - Mythril Ring
21CDDF46 - Orichalcum Ring
21CDDF5E - Soldier Earring
21CDDF76 - Fencer Earring
21CDDF8E - Mage Earring
21CDDFA6 - Slayer Earring
21CDDFBE - Medal
21CDDFD6 - Moon Amulet
21CDDFEE - Star Charm
21CDE006 - Cosmic Arts
21CDE01E - Shade Archive
21CDE036 - Shade Archive+
21CDE04E - Full Bloom
21CDE066 - Full Bloom+
21CDE07E - Draw Ring
21CDE096 - Lucky Ring
```

# Ability Description Values:

(Value - 1) is for the ability's name. For example, "Guard"'s value is 866C while "Blocks Attacks"' value is 866D.

```
866D - Guard
9E61 - Upper Slash
B99E - Horizontal Slash
B996 - Finishing Leap
B9A2 - Retaliating Slash
B98C - Slapshot
B98E - Dodge Slash
CE73 - Flash Step
B990 - Sliding Dash
CE79 - Round Break
B992 - Guard Break
B994 - Explosion
B99A - Aerial Sweep
CE75 - Aerial Dive
B99C - Aerial Spiral
B9A0 - Aerial Finish
CE77 - Magnet Splash
B998 - Counterguard
BBCB - Auto Valor
BBCD - Auto Wisdom
CE8C - Auto Limit
BBCF - Auto Master
BBD1 - Auto Final
BBD3 - Auto Summon
B2F4 - Donald Fire
B2F6 - Donald Blizzard
B2F8 - Donald Thunder
B2FA - Donald Cure
BC7E - Goofy Tornado
BC97 - Goofy Bash
BC82 - Goofy Turbo
BC84 - Slash Frenzy
BC86 - Quickplay
BC88 - Divider
B30A - Healing Water
B30C - Furious Shout
BC99 - Ferocious Rush
BC9B - Blazing Fury
BC9D - Icy Terror
BC9F - Bolts of Sorrow
BCA1 - Mushu Fire
BCA3 - Flametongue
BCA9 - Dark Aura
BCA5 - Dark Shield
B31F - Cure Potion
BCAB - Fierce Claw
BCAD - Groundshaker
B325 - Healing Herb
BCB9 - No Mercy
BBCB - Rain Storm
BCBD - Bone Smash
BCB5 - Scouting Disk
BCB7 - Slow 2
B32F - Slow 3
B626 - Pulsing Thunder
B336 - Trinity Limit
B338 - Fantasia
B33A - Flare Force
B33C - Tornado Fusion
B33E - Teamwork
B340 - Trick Fantasy
B342 - Overdrive
B344 - Howling Moon
B346 - Applause, Applause
B348 - Dragonblaze
B34A - Eternal Session
B34C - King's Pride
B34E - Treasure Island
B350 - Complete Compilement
9F74 - Scan
A859 - Aerial Recovery
CE29 - Combo Master
AF64 - Combo Plus
AF66 - Air Combo Plus
BBD5 - Combo Boost
BBD7 - Air Combo Boost
BBD9 - Reaction Boost
BBDB - Finishing Plus
BBDD - Negative Combo
BBDF - Berserk Charge
BBE1 - Damage Drive
BBE3 - Drive Boost
BBE5 - Form Boost
BBE7 - Summon Boost
BBE9 - Combination Boost
BBEB - Experience Boost
BBED - Leaf Bracer
BBEF - Magic Lock-on
CE2D - Light & Darkness
BBF3 - Draw
BBF5 - Jackpot
BBF7 - Lucky Lucky
CE2B - Drive Converter
BBF9 - Fire Boost
BBFB - Blizzard Boost
BBFD - Thunder Boost
BBFF - Item Boost
BC01 - MP Rage
BC03 - MP Haste
BC13 - MP Hastera
BC15 - MP Hastega
BC05 - Defender
CE2F - Damage Control
BC07 - Second Chance
BC09 - Once More
BBF1 - No Experience
BC0B - Auto-Limit
BC0D - Auto Change
BC0F - Hyper Healing
BC11 - Auto Healing
D00C - Protect
D00E - Protectra
D010 - Protectga
```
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