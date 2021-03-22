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

The table below lists only the important events. Full list can be found [here](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Progress-Flags).

| Address | Value | Flag                  | Importance                                                  |
|---------|------:|-----------------------|-------------------------------------------------------------|
| 032D806 | 2     | TT_203_END_L          | Show Twilight Town in Journal                               |
| 032D819 | 4     | TT_013_END            | Enable Data Axel Portal                                     |
| 032D81B | 10    | TT_FM_AXE_RE_CLEAR    | Pink Data Axel Portal                                       |
| 032D840 | 4     | HB_102_END            | Show Hollow Bastion in Journal                              |
| 032D845 | 8     | HB_418_END            | Enable Data Demyx Portal                                    |
| 032D847 | 8     | HB_905_END            | Enable Torn Page Detection for 100 Acre Wood                |
| 032D851 | 8     | HB_hb_event_507       | Rename Hollow Bastion into Radiant Garden                   |
| 032D853 | 8     | HB_FM_COM_VEX_END     | Enable Data Vexen Portal                                    |
| 032D853 | 10    | HB_FM_COM_LEX_END     | Enable Data Lexaeus Portal                                  |
| 032D853 | 20    | HB_FM_COM_LAR_END     | Enable Data Larxene Portal                                  |
| 032D853 | 40    | HB_FM_COM_ZEX_END     | Enable Data Zexion Portal                                   |
| 032D853 | 80    | HB_FM_COM_MAR_END     | Enable Data Marluxia Portal                                 |
| 032D856 | 1     | HB_FM_VEX_RE_CLEAR    | Pink Data Vexen Portal                                      |
| 032D856 | 2     | HB_FM_LEX_RE_CLEAR    | Pink Data Lexaeus Portal                                    |
| 032D856 | 4     | HB_FM_ZEX_RE_CLEAR    | Pink Data Zexion Portal                                     |
| 032D856 | 20    | HB_FM_DEM_RE_CLEAR    | Pink Data Demyx Portal                                      |
| 032D856 | 80    | HB_FM_MAR_RE_CLEAR    | Pink Data Marluxia Portal                                   |
| 032D857 | 1     | HB_FM_LAR_RE_CLEAR    | Pink Data Larxene Portal                                    |
| 032D860 | 4     | BB_102_END            | Show Beast's Castle in Journal                              |
| 032D864 | 80    | BB_FM_XAL_RE_CLEAR    | Pink Data Xaldin Portal                                     |
| 032D865 | 1     | BB_216_END            | Enable Data Xaldin Portal                                   |
| 032D886 | 8     | HE_HE_EVENT_102       | Show Olympus Coliseum in Journal                            |
| 032D8A4 | 10    | AL_103_END            | Show Agrabah in Journal                                     |
| 032D8C0 | 2     | MU_102_END            | Show Land of Dragons in Journal                             |
| 032D8E0 | 2     | PO_001_END            | Show 100 Acre Wood in Journal                               |
| 032D900 | 8     | LK_103_END            | Show Pride Lands in Journal                                 |
| 032D920 | 4     | LM_102_END            | Show Atlantica in Journal                                   |
| 032D940 | 4     | DC_102_END            | Show Disney Castle in Journal                               |
| 032D960 | 2     | WI_101_END            | Show Timeless River in Journal                              |
| 032D980 | 4     | NM_102_END            | Show Halloween Town in Journal                              |
| 032D9C0 | 10    | CA_101_END            | Show Port Royal in Journal                                  |
| 032D9E0 | 2     | TR_101_END            | Show Space Paranoids in Journal                             |
| 032DA00 | 20    | EH_eh_event_101       | Show The World that Never Was in Journal                    |
| 032DA06 | 80    | EH_JIMMNY_FULL_OPEN   | Jiminy Journal in Postgame State                            |
| 032DA08 | 4     | EH_FINAL_CHANCE_START | Enable Final Form Forcing                                   |
| 032DA09 | 1     | EH_GAME_COMPLETE      | Enable Data Xemnas, Xigbar, Saix, Luxord, and Roxas Portals |
| 032DA09 | 40    | EH_FM_ROX_RE_CLEAR    | Pink Data Roxas Portal                                      |
| 032DA09 | 80    | EH_FM_XIG_RE_CLEAR    | Pink Data Xigbar Portal                                     |
| 032DA0A | 1     | EH_FM_SAI_RE_CLEAR    | Pink Data Saix Portal                                       |
| 032DA0A | 2     | EH_FM_LUX_RE_CLEAR    | Pink Data Luxord Portal                                     |
| 032DA0A | 4     | EH_FM_XEM_RE_CLEAR    | Pink Data Xemnas Portal                                     |