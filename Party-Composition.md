# Party Modifier

```
patch=1,EE,2032F068,extended,DDCCBBAA //World of Darkness
patch=1,EE,2032F06C,extended,DDCCBBAA //Twilight Town
patch=1,EE,2032F070,extended,DDCCBBAA //Destiny Islands
patch=1,EE,2032F074,extended,DDCCBBAA //Hollow Bastion/Radiant Garden
patch=1,EE,2032F078,extended,DDCCBBAA //Beast's Castle
patch=1,EE,2032F07C,extended,DDCCBBAA //Olympus Coliseum
patch=1,EE,2032F080,extended,DDCCBBAA //Agrabah
patch=1,EE,2032F084,extended,DDCCBBAA //The Land of Dragons
patch=1,EE,2032F088,extended,DDCCBBAA //100 Acre Wood
patch=1,EE,2032F08C,extended,DDCCBBAA //Pride Lands
patch=1,EE,2032F090,extended,DDCCBBAA //Atlantica
patch=1,EE,2032F094,extended,DDCCBBAA //Disney Castle
patch=1,EE,2032F098,extended,DDCCBBAA //Timeless River
patch=1,EE,2032F09C,extended,DDCCBBAA //Halloween Town
patch=1,EE,2032F0A0,extended,DDCCBBAA //World Map (With Gummi Ship, not GoA)
patch=1,EE,2032F0A4,extended,DDCCBBAA //Port Royal
patch=1,EE,2032F0A8,extended,DDCCBBAA //Space Paranoids
patch=1,EE,2032F0AC,extended,DDCCBBAA //The World That Never Was

//Universal Modifier
patch=1,EE,4032F068,extended,00120001
patch=1,EE,DDCCBBAA,extended,00000000
```

| Code | Party Member |
|:----:| ------------ |
|  00  | Sora         |
|  01  | Donald       |
|  02  | Goofy        |
|  03  | Guest        |
|  81  | Forced Donald|
|  82  | Forced Goofy |
|  83  | Forced Guest |
|  04  | Valor Form   |
|  05  | Wisdom Form  |
|  06  | Limit Form   |
|  07  | Master Form  |
|  08  | Final Form   |
|  09  | Anti Form    |
|  0A  | Mickey       |
|  12  | None         |

Notes:
- This affects all worlds. Going into most cutscenes will revert that world's party back to what it's supposed to be.
- If you put no normally playable characters, you'll be able to play as a party member.
- If you put absolutely nobody, it will softlock.
- If you put a form as a party member, you'll stay there the entire time the code is active.
- Mickey can't use Pearl or his usual RC.
- Values 0B to 11 contains T-posing Sora in various forms.
- Other values seem to be empty too, but the game always uses 12 for that purpose.

# Exceptions

These fights won't spawn any party members, so changing them does nothing.

- Bailey Nobodies
- Ravine Trail Heartless
- Minnie Escort
- Riku
- Armor Xemnas II
- Xemnas II (can only fit 1 party member)

# Extended World Party Modifier

These codes can be used to modify what the values above refers to by inputting new UCM into the addresses below. Can kinda break things and haven't been extensively tested, so be careful.

| Offset | Type  | Content     |
|-------:|-------|-------------|
|      0 | Short | Sora        |
|      2 | Short | Donald      |
|      4 | Short | Goofy       |
|      6 | Short | Guest       |
|      8 | Short | Valor Form  |
|      A | Short | Wisdom Form |
|      C | Short | Limit Form  |
|      E | Short | Master Form |
|     10 | Short | Final Form  |
|     12 | Short | Anti Form   |
|     14 | Short | Mickey      |

| Address | Party                                                  |
|---------|--------------------------------------------------------|
| 1CE0B68 | Default (Hooded Mickey)                                |
| 1CE0B7C | Default (Normal Mickey)                                |
| 1CE0BD0 | Default (Normal Mickey Again?)                         |
| 1CE0C04 | Simulated Twilight Town                                |
| 1CE0C38 | Simulated Twilight Town (DW Roxas)                     |
| 1CE0C6C | Twilight Town 1 (KHI Sora) (Unused in GoA Randomizer?) |
| 1CE0CA0 | Hollow Bastion                                         |
| 1CE0CD4 | 100 Acre Wood                                          |
| 1CE0D08 | Disney Castle                                          |
| 1CE0D3C | World Map                                              |
| 1CE0D70 | World of Darkness                                      |
| 1CE0DA4 | Destiny Island                                         |
| 1CE0DD8 | Port Royal (Normal Jack)                               |
| 1CE0E74 | Port Royal (Barbossa)                                  |
| 1CE0EA8 | Port Royal 2 (Undead Jack)                             |
| 1CE0EDC | Olympus Coliseum                                       |
| 1CE0F78 | Agrabah                                                |
| 1CE0FAC | Halloween Town (Halloween Town & Jack)                 |
| 1CE0FE0 | Halloween Town (Christmas Town)                        |
| 1CE1014 | Halloween Town (Christmas Jack)                        |
| 1CE1048 | Beast's Castle                                         |
| 1CE107C | Land of Dragons (Ping)                                 |
| 1CE10B0 | Land of Dragons (Mulan)                                |
| 1CE10E4 | The World that Never Was                               |
| 1CE114C | The World that Never Was (Immortal Riku)               |
| 1CE11E8 | Space Paranoids                                        |
| 1CE121C | Timeless River                                         |
| 1CE1250 | Pride Lands                                            |
| 1CE1284 | Atlantica                                              |