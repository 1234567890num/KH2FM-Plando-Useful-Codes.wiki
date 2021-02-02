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

# Misc

```
patch=1,EE,0032DFC8,extended,000000XX //Difficulty (0=Beginner, 1=Standard, 2=Proud, 3=Critical)
patch=1,EE,2032DF70,extended,XXXXXXXX //Current Munny
patch=1,EE,2032F210,extended,XXXXXXXX //Current EXP (for everyone)
patch=1,EE,2032DF74,extended,XXXXXXXX //Current Playtime in frames (60 frames per second)
patch=1,EE,20330560,extended,XXXXXXXX //Synthesis EXP (Moogle Rank 9 requires 1980 SEXP)

//# of Times Saved by Mickey
patch=1,EE,1032F8E0,extended,0000MMMM //Mickey points (determine chances of Mickey appearing)
patch=1,EE,1032F8E2,extended,0000MMMM //Shown in final end screen

//Ability to Pause (0=pause enabled, 1=paused, 2=pause disabled, 3=menu, 4=dying, 5=continue screen)
patch=1,EE,00347E08,extended,0000000P
```