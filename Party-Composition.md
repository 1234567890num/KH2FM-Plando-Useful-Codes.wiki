# Party Modifier

```
patch=1,EE,2032F0XX,extended,DDCCBBAA

XX: Depending on world
68 = World of Darkness
6C = Twilight Town
70 = Destiny Islands
74 = Hollow Bastion/Radiant Garden
78 = Beast's Castle
7C = Olympus Coliseum
80 = Agrabah
84 = The Land of Dragons
88 = 100 Acre Wood
8C = Pride Lands
90 = Atlantica
94 = Disney Castle
98 = Timeless River
9C = Halloween Town
A0 = World Map (With Gummi Ship, not GoA)
A4 = Port Royal
A8 = Space Paranoids
AC = The World That Never Was

AA/BB/CC/DD: Party Members
00 = Sora
01 = Donald
02 = Goofy
03 = Guest
81 = Forced Donald
82 = Forced Goofy
83 = Forced Guest
04 = Valor Form
05 = Wisdom Form
06 = Limit Form
07 = Master Form
08 = Final Form
09 = Anti Form
0A = Mickey (can't use Pearl)
12 = None
```

# Universal Party Modifier

This affects in all worlds. Going into a cutscene will revert that world's party back to what it's supposed to be.

```
patch=1,EE,4032F068,extended,00120001
patch=1,EE,DDCCBBAA,extended,00000000
```

Notes:
- If you put no playable characters, you'll be able to play as a party member.
- If you put absolutely nobody, it will softlock.
- If you put a form as a party member, you'll stay there while the code is active.
- Values 0B to 11 contains T-posing Sora in various forms.
- Other values seem to be empty too, but the game always uses 12 for that purpose.

Exceptions:
- Bailey Nobodies
- Ravine Trail Heartless
- Minnie Escort
- Riku
- Armored Xemnas II
- Xemnas II (can only fit 1 party member)