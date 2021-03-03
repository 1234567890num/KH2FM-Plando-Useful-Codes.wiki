# GoA Doors

X = 1 for removed doors and 3 for available doors.

```
patch=1,EE,01C5A474,extended,000009CX //The World that Never Was Door
patch=1,EE,01C5A4B4,extended,000009CX //Land of Dragons Door
patch=1,EE,01C5A4F4,extended,000009CX //Beast's Castle Door
patch=1,EE,01C5A534,extended,000009CX //Halloween Town Door
patch=1,EE,01C5A574,extended,000009CX //Agrabah Door
patch=1,EE,01C5A5B4,extended,000009CX //Olympus Coliseum Door
patch=1,EE,01C5A5F4,extended,000009CX //Pride Lands Door
patch=1,EE,01C5A634,extended,000009CX //Twilight Town Door
patch=1,EE,01C5A674,extended,000009CX //Hollow Bastion Door
patch=1,EE,01C5A6B4,extended,000009CX //Port Royal Door
patch=1,EE,01C5A6F4,extended,000009CX //Disney Castle Door
patch=1,EE,01C5A734,extended,000009CX //Space Paranoids Door
patch=1,EE,01C5A774,extended,000009CX //Simulated Twilight Town Door
```

Note: Make sure to put these codes into "inside GoA" conditionals. Otherwise stuff might break in other places.

# Olympus Cups

```
patch=1,EE,1032DECC,extended,0000AAAA
```

AAAA is a bitmask.

| Value | Unlocked Cup         |
|------:|----------------------|
|    2  | Pain & Panic         |
|    8  | Titan                |
|   10  | Goddess of Fate      |
|   20  | Pain & Panic Paradox |
|   40  | ??? (Default)        |
|   80  | Titan Paradox        |
|  100  | Hades Paradox        |
|  200  | Cerberus             |
|  400  | Cerberus Paradox     |
|  800  | ??? (Default)        |
| 1000  | ??? (Default)        |
| 2000  | ??? (Default)        |
| 4000  | ??? (Default)        |
| 8000  | ??? (Default)        |

Notes:
- Entering a menu without any available options crashes the game.
- Unlisted value might not do anything...? Still pretty untested.
- GoA mod edits this value at several places, so account for that when you use this code.

# Story Flags

Disabling the flags allow you to replay one-time events (boss fights, minigames, etc). However, this won't automatically move you to the Event IDs that lets you do those events in the first place, so you'll have to edit those manually too.

The table below lists only the important events such as flags that prompt the world to show up in Jiminy's Journal (you can't check out that world's status otherwise) and the flag that enables Final Form Forcing. Full list can be found [here](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Progress-Flags).

| Address | Value | Flag                  |
|---------|------:|-----------------------|
| 032D806 |     2 | TT_203_END_L          |
| 032D840 |     4 | HB_102_END            |
| 032D860 |     4 | BB_102_END            |
| 032D886 |     8 | HE_HE_EVENT_102       |
| 032D8A4 |    10 | AL_103_END            |
| 032D8C0 |     2 | MU_102_END            |
| 032D8E0 |     2 | PO_001_END            |
| 032D900 |     8 | LK_103_END            |
| 032D920 |     4 | LM_102_END            |
| 032D940 |     4 | DC_102_END            |
| 032D960 |     2 | WI_101_END            |
| 032D980 |     4 | NM_102_END            |
| 032D9C0 |    10 | CA_101_END            |
| 032D9E0 |     2 | TR_101_END            |
| 032DA00 |    20 | EH_eh_event_101       |
| 032DA06 |    80 | EH_JIMMNY_FULL_OPEN   |
| 032DA08 |     4 | EH_FINAL_CHANCE_START |

