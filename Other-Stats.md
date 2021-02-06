# Starting Abilities

```
//Sora's Critical Starting Abilities
patch=1,EE,11D18DDC,extended,0000XXXX //Finishing Plus
patch=1,EE,11D18DDE,extended,0000XXXX //Reaction Boost
patch=1,EE,11D18DE0,extended,0000XXXX //MP Hastera
patch=1,EE,11D18DE2,extended,0000XXXX //No Experience
patch=1,EE,11D18DE4,extended,0000XXXX //Lucky Lucky
patch=1,EE,11D18DE6,extended,0000XXXX //Lucky Lucky
patch=1,EE,11D18DE8,extended,0000XXXX //Draw

//Donald's Starting Abilities
patch=1,EE,11D16EE0,extended,0000XXXX //Donald Thunder
patch=1,EE,11D16EE2,extended,0000XXXX //Donald Cure

//Goofy's Starting Abilities
patch=1,EE,11D16F62,extended,0000XXXX //Goofy Bash
patch=1,EE,11D16F64,extended,0000XXXX //Item Boost
```

# Settings

```
patch=1,EE,1032FCD4,extended,0000XXXX
```

XXXX is a bitmask.

| Category          | Value | Configuration  |
|-------------------|------:|----------------|
| Vibration         |     1 | ON             |
| Sound             |     2 | Stereo         |
| Sound             |     4 | Pro Logic II   |
| Navigational Map  |     8 | ON             |
| Field Camera      |    10 | Manual         |
| Right Stick       |    20 | Command Menu   |
| Command Menu      |    40 | Kingdom Hearts |
| Camera Left/Right |    80 | Reverse        |
| Camera Up/Down    |   100 | Reverse        |
| Summon Effects    |   200 | Full           |
| Summon Effects    |   400 | Auto           |

Notes:
- Configurations not listed have the value 0.
- It's impossible to have Manual Field Camera and Command Menu Right Stick simultaneously.

# Playtime

Values are in frames (60 frames per second).

```
patch=1,EE,2032DF74,extended,XXXXXXXX //Universal
patch=1,EE,2032DF80,extended,XXXXXXXX //World of Darkness
patch=1,EE,2032DF84,extended,XXXXXXXX //Twilight Town
patch=1,EE,2032DF88,extended,XXXXXXXX //Destiny Islands
patch=1,EE,2032DF8C,extended,XXXXXXXX //Hollow Bastion
patch=1,EE,2032DF90,extended,XXXXXXXX //Beast's Castle
patch=1,EE,2032DF94,extended,XXXXXXXX //Olympus Coliseum
patch=1,EE,2032DF98,extended,XXXXXXXX //Agrabah
patch=1,EE,2032DF9C,extended,XXXXXXXX //Land of Dragons
patch=1,EE,2032DFA0,extended,XXXXXXXX //100 Acre Wood
patch=1,EE,2032DFA4,extended,XXXXXXXX //Pride Lands
patch=1,EE,2032DFA8,extended,XXXXXXXX //Atlantica
patch=1,EE,2032DFAC,extended,XXXXXXXX //Disney Castle
patch=1,EE,2032DFB0,extended,XXXXXXXX //Timeless River
patch=1,EE,2032DFB4,extended,XXXXXXXX //Halloween Town
patch=1,EE,2032DFB8,extended,XXXXXXXX //World Map
patch=1,EE,2032DFBC,extended,XXXXXXXX //Port Royal
patch=1,EE,2032DFC0,extended,XXXXXXXX //Space Paranoids
patch=1,EE,2032DFC4,extended,XXXXXXXX //The World that Never Was
```

# Running Speed

Values are in float. Default values are notated in parentheses.

```
patch=1,EE,21CE2FE4,extended,XXXXXXXX //Sora, Roxas, DW Roxas (8)
patch=1,EE,21CE3018,extended,XXXXXXXX //Valor Form (12)
patch=1,EE,21CE304C,extended,XXXXXXXX //Wisdom Form (12)
patch=1,EE,21CE3080,extended,XXXXXXXX //Master Form (10)
patch=1,EE,21CE30B4,extended,XXXXXXXX //Final Form (16)
patch=1,EE,21CE30E8,extended,XXXXXXXX //Anti Form (16)
patch=1,EE,21CE311C,extended,XXXXXXXX //Lion Sora (18)
patch=1,EE,21CE3150,extended,XXXXXXXX //Mermaid Sora (7)
patch=1,EE,21CE3184,extended,XXXXXXXX //Donald (8)
patch=1,EE,21CE31B8,extended,XXXXXXXX //Bird Donald(18)
patch=1,EE,21CE31EC,extended,XXXXXXXX //Goofy (8)
patch=1,EE,21CE3220,extended,XXXXXXXX //Tortoise Goofy (18)
patch=1,EE,21CE3254,extended,XXXXXXXX //Aladdin (8)
patch=1,EE,21CE3288,extended,XXXXXXXX //Auron (8)
patch=1,EE,21CE32BC,extended,XXXXXXXX //Mulan (8)
patch=1,EE,21CE32F0,extended,XXXXXXXX //Ping (8)
patch=1,EE,21CE3324,extended,XXXXXXXX //Tron (8)
patch=1,EE,21CE3358,extended,XXXXXXXX //Mickey (8)
patch=1,EE,21CE338C,extended,XXXXXXXX //Beast (8)
patch=1,EE,21CE33C0,extended,XXXXXXXX //Jack Skellington (8)
patch=1,EE,21CE33F4,extended,XXXXXXXX //Simba (18)
patch=1,EE,21CE3428,extended,XXXXXXXX //Jack Sparrow (8)
patch=1,EE,21CE345C,extended,XXXXXXXX //Riku (8)
patch=1,EE,21CE3490,extended,XXXXXXXX //Sora on Carpet (20)
patch=1,EE,21CE34C4,extended,XXXXXXXX //??? (50)
patch=1,EE,21CE34F8,extended,XXXXXXXX //Dice Sora (8)
patch=1,EE,21CE352C,extended,XXXXXXXX //Card Sora (8)
patch=1,EE,21CE3560,extended,XXXXXXXX //??? (40)
patch=1,EE,21CE3594,extended,XXXXXXXX //World Map (30)
patch=1,EE,21CE35C8,extended,XXXXXXXX //??? (45)
patch=1,EE,21CE35FC,extended,XXXXXXXX //??? (12)
patch=1,EE,21CE3630,extended,XXXXXXXX //??? (20)
patch=1,EE,21CE3664,extended,XXXXXXXX //Limit Form (8)
```

# Misc

```
patch=1,EE,0032DFC8,extended,000000XX //Difficulty (0=Beginner, 1=Standard, 2=Proud, 3=Critical)
patch=1,EE,2032DF70,extended,XXXXXXXX //Current Munny
patch=1,EE,2032F210,extended,XXXXXXXX //Current EXP (for everyone)
patch=1,EE,20330560,extended,XXXXXXXX //Synthesis EXP (Moogle Rank 9 requires 1980 SEXP)

//# of Times Saved by Mickey
patch=1,EE,1032F8E0,extended,0000MMMM //Mickey points (determine chances of Mickey appearing)
patch=1,EE,1032F8E2,extended,0000MMMM //Shown in final end screen

//Ability to Pause (0=pause enabled, 1=paused, 2=pause disabled, 3=menu, 4=dying, 5=continue screen)
patch=1,EE,00347E08,extended,0000000P
```