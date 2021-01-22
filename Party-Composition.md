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
- If you put no playable characters, you'll be able to play as a party member.
- If you put absolutely nobody, it will softlock.
- If you put a form as a party member, you'll stay there the entire time the code is active.
- Mickey can't use Pearl or his usual RC.
- Values 0B to 11 contains T-posing Sora in various forms.
- Other values seem to be empty too, but the game always uses 12 for that purpose.

# Universal Party Modifier

This affects all worlds. Going into most cutscenes will revert that world's party back to what it's supposed to be.

```
patch=1,EE,4032F068,extended,00120001
patch=1,EE,DDCCBBAA,extended,00000000
```

# Exceptions

- Bailey Nobodies
- Ravine Trail Heartless
- Minnie Escort
- Riku
- Armor Xemnas II
- Xemnas II (can only fit 1 party member)

You're going to have to change one of the spawns into the party member in these cases.