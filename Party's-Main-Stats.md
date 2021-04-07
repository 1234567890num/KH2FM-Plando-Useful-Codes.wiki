# Current Stats

| Offset | Type      | Content           |
|:------:|-----------|-------------------|
|    0   | Short     | Equipped Weapon   |
|    2   | Short     | ???               |
|    4   | Byte      | Current HP        |
|    5   | Byte      | Max HP            |
|    6   | Byte      | Current MP        |
|    7   | Byte      | Max MP            |
|    8   | Byte      | AP Boosts         |
|    9   | Byte      | Power Boosts      |
|    A   | Byte      | Magic Boosts      |
|    B   | Byte      | Defense Boosts    |
|    C   | Byte      | Dream Weapon      |
|    D   | Byte      | ???               |
|    E   | Byte      | ???               |
|    F   | Byte      | Level             |
|   10   | Byte      | Armor Slots       |
|   11   | Byte      | Accessory Slots   |
|   12   | Byte      | Item Slots        |
|   13   | Byte      | ???               |
|   14   | Short[8]  | Armors            |
|   24   | Short[8]  | Accessories       |
|   34   | Short[8]  | Items             |
|   44   | Short[8]  | Items Auto Reload |
|   54   | Short[80] | Abilities         |
|   F4   | Byte      | AI Battle Style   |
|   F5   | Byte      | AI Potion         |
|   F6   | Byte      | AI Hi-Potion      |
|   F7   | Byte      | AI Ether          |
|   F8   | Byte      | AI Elixir         |
|   F9   | Byte      | AI Mega-Potion    |
|   FA   | Byte      | AI Mega-Ether     |
|   FB   | Byte      | AI Megalixir      |
|   FC   | Byte[4]   | AI Abilities      |

| Address | Character        |
|---------|------------------|
| 032E020 | Sora             |
| 032E134 | Donald           |
| 032E248 | Goofy            |
| 032E35C | Mickey           |
| 032E470 | Auron            |
| 032E584 | Mulan            |
| 032E698 | Aladdin          |
| 032E7AC | Jack Sparrow     |
| 032E8C0 | Beast            |
| 032E9D4 | Jack Skellington |
| 032EAE8 | Simba            |
| 032EBFC | Tron             |
| 032ED10 | Riku             |

Notes:
- Ability slots 70-74 are used by GoA for growth abilities and slot 75 for Trinity Limit
- Sora has a default AP Boost of 50 at Critical and 2 at other difficulties. The rest all are 0 by default.
- In normal play you can apply a max of 100 boosts of each stat to each character.
- The game won't level you down even if you don't have the required EXP.
- An equipped ability has a value of 0x8000 added to the ID (ex: Guard's value is 0x0052 while unequipped and 0x8052 while equipped).
- Make sure to have a maximum of 80 VISIBLE abilities per person (which includes abilities from weapons but not armors or accessories).
- There might be more slots for AI Abilities, but 4 are the most one can have normally (that character being Donald).

## AI Values

| Value | AI Battle Style   |
|:-----:|-------------------|
|   00  | Technic Attack    |
|   01  | Target Attack     |
|   02  | Huddle Attack     |
|   03  | Party Attack      |
|   04  | Sora Attack       |
|   05  | Relentless Attack |

| Value | AI Abilities  |
|:-----:|---------------|
|   00  | Free          |
|   01  | Well-Balanced |
|   02  | Rare          |

Note: Sora and Mickey's AI shouldn't affect anything. Ally Mickey's AI should be completely separate Playable Mickey's.

---

# Starting Stats

| Offset | Type      | Content                    |
|:------:|-----------|----------------------------|
|    0   | Short     | Enable Flag                |
|    2   | Byte      | Character ID               |
|    3   | Byte      | HP                         |
|    4   | Byte      | MP                         |
|    5   | Byte      | AP Boosts                  |
|    6   | Byte      | Power Boosts               |
|    7   | Byte      | Magic Boosts               |
|    8   | Byte      | Defense Boosts             |
|    9   | Byte      | Armor Slots                |
|    A   | Byte      | Accessory Slots            |
|    B   | Byte      | Item Slots                 |
|    C   | Short[32] | Starting Items & Abilities |

| Address | Character           |
|---------|---------------------|
| 1D16E50 | Sora (Non-Critical) |
| 1D16ED0 | Donald              |
| 1D16F50 | Goofy               |
| 1D16FD0 | Mickey              |
| 1D17050 | Auron               |
| 1D170D0 | Mulan               |
| 1D17150 | Aladdin             |
| 1D171D0 | Jack Sparrow        |
| 1D17250 | Beast               |
| 1D172D0 | Jack Skellington    |
| 1D17350 | Simba               |
| 1D173D0 | Tron                |
| 1D17450 | Riku                |
| 1D174D0 | Valor Form          |
| 1D17550 | Wisdom Form         |
| 1D175D0 | Limit Form          |
| 1D17650 | Master Form         |
| 1D176D0 | Final Form          |
| 1D17750 | Anti Form           |
| 1D177D0 | Lion Sora           |
| 1D17850 | Dual-Wield Roxas    |
| 1D18DD0 | Sora (Critical)     |

Notes:
- Enable Flag = 0 if enabled, 1 if disabled, 7 if Critical only.
- Starting stuff will be equipped if it's a battle consumable and put into inventory otherwise.
- Abilities will be equipped if the value 0x8000 is added (see above note).