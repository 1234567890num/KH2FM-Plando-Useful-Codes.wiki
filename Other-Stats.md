# Settings

| PS2 Address | PC Address |   Anchor  | Value            |
|:-----------:|:----------:|:---------:|------------------|
|   032FCD4   |   09AB214  | Save+41A4 | Settings Bitmask |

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

| PS2 Address | PC Address |   Anchor  | World                    |
|:-----------:|:----------:|:---------:|--------------------------|
|   032DF74   |   09A94B4  | Save+2444 | Universal                |
|   032DF80   |   09A94C0  | Save+2450 | World of Darkness        |
|   032DF84   |   09A94C4  | Save+2454 | Twilight Town            |
|   032DF88   |   09A94C8  | Save+2458 | Destiny Islands          |
|   032DF8C   |   09A94CC  | Save+245C | Hollow Bastion           |
|   032DF90   |   09A94D0  | Save+2460 | Beast's Castle           |
|   032DF94   |   09A94D4  | Save+2464 | Olympus Coliseum         |
|   032DF98   |   09A94D8  | Save+2468 | Agrabah                  |
|   032DF9C   |   09A94DC  | Save+246C | Land of Dragons          |
|   032DFA0   |   09A94E0  | Save+2470 | 100 Acre Wood            |
|   032DFA4   |   09A94E4  | Save+2474 | Pride Lands              |
|   032DFA8   |   09A94E8  | Save+2478 | Atlantica                |
|   032DFAC   |   09A94EC  | Save+247C | Disney Castle            |
|   032DFB0   |   09A94F0  | Save+2480 | Timeless River           |
|   032DFB4   |   09A94F4  | Save+2484 | Halloween Town           |
|   032DFB8   |   09A94F8  | Save+2488 | World Map                |
|   032DFBC   |   09A94FC  | Save+248C | Port Royal               |
|   032DFC0   |   09A9500  | Save+2490 | Space Paranoids          |
|   032DFC4   |   09A9504  | Save+2494 | The World that Never Was |

# End Screen Stats

| PS2 Address | PC Address |   Anchor  | Value               |
|:-----------:|:----------:|:---------:|---------------------|
|   032DFC8   |   09A9508  | Save+2498 | Game Difficulty     |
|   032F8E2   |   09AAE22  | Save+3DB2 | Saved by Mickey     |
|   032FB00   |   09AB040  | Save+3FD0 | Healed Party        |
|   032FB02   |   09AB042  | Save+3FD2 | ???                 |
|   032FB04   |   09AB044  | Save+3FD4 | Used Valor Form     |
|   032FB06   |   09AB046  | Save+3FD6 | Used Wisdom Form    |
|   032FB08   |   09AB048  | Save+3FD8 | Used Limit Form     |
|   032FB0A   |   09AB04A  | Save+3FDA | Used Master Form    |
|   032FB0C   |   09AB04C  | Save+3FDC | Used Final Form     |
|   032FB0E   |   09AB04E  | Save+3FDE | Used Anti Form      |
|   032FB10   |   09AB050  | Save+3FE0 | Used Chicken Little |
|   032FB12   |   09AB052  | Save+3FE2 | Used Genie          |
|   032FB14   |   09AB054  | Save+3FE4 | Used Stitch         |
|   032FB16   |   09AB056  | Save+3FE6 | Used Peter Pan      |

Note: Game difficulty -> 0=Beginner, 1=Standard, 2=Proud, 3=Critical

# Running Speed (PREF)

Values are in float. Default values are notated in parentheses.

| PS2 Address | PC Address |   Anchor   | Character (Default)       |
|:-----------:|:----------:|:----------:|---------------------------|
|   1CE2FE4   |   2A71A94  | Sys3+17CE4 | Sora, Roxas, DW Roxas (8) |
|   1CE3018   |   2A71AC8  | Sys3+17D18 | Valor Form (12)           |
|   1CE304C   |   2A71AFC  | Sys3+17D4C | Wisdom Form (12)          |
|   1CE3080   |   2A71B30  | Sys3+17D80 | Master Form (10)          |
|   1CE30B4   |   2A71B64  | Sys3+17DB4 | Final Form (16)           |
|   1CE30E8   |   2A71B98  | Sys3+17DE8 | Anti Form (16)            |
|   1CE311C   |   2A71BCC  | Sys3+17E1C | Lion Sora (18)            |
|   1CE3150   |   2A71C00  | Sys3+17E50 | Mermaid Sora (7)          |
|   1CE3184   |   2A71C34  | Sys3+17E84 | Donald (8)                |
|   1CE31B8   |   2A71C68  | Sys3+17EB8 | Bird Donald(18)           |
|   1CE31EC   |   2A71C9C  | Sys3+17EEC | Goofy (8)                 |
|   1CE3220   |   2A71CD0  | Sys3+17F20 | Tortoise Goofy (18)       |
|   1CE3254   |   2A71D04  | Sys3+17F54 | Aladdin (8)               |
|   1CE3288   |   2A71D38  | Sys3+17F88 | Auron (8)                 |
|   1CE32BC   |   2A71D6C  | Sys3+17FBC | Mulan (8)                 |
|   1CE32F0   |   2A71DA0  | Sys3+17FF0 | Ping (8)                  |
|   1CE3324   |   2A71DD4  | Sys3+18024 | Tron (8)                  |
|   1CE3358   |   2A71E08  | Sys3+18058 | Mickey (8)                |
|   1CE338C   |   2A71E3C  | Sys3+1808C | Beast (8)                 |
|   1CE33C0   |   2A71E70  | Sys3+180C0 | Jack Skellington (8)      |
|   1CE33F4   |   2A71EA4  | Sys3+180F4 | Simba (18)                |
|   1CE3428   |   2A71ED8  | Sys3+18128 | Jack Sparrow (8)          |
|   1CE345C   |   2A71F0C  | Sys3+1815C | Riku (8)                  |
|   1CE3490   |   2A71F40  | Sys3+18190 | Sora on Carpet (20)       |
|   1CE34C4   |   2A71F74  | Sys3+181C4 | ??? (50)                  |
|   1CE34F8   |   2A71FA8  | Sys3+181F8 | Dice Sora (8)             |
|   1CE352C   |   2A71FDC  | Sys3+1822C | Card Sora (8)             |
|   1CE3560   |   2A72010  | Sys3+18260 | ??? (40)                  |
|   1CE3594   |   2A72044  | Sys3+18294 | World Map (30)            |
|   1CE35C8   |   2A72078  | Sys3+182C8 | ??? (45)                  |
|   1CE35FC   |   2A720AC  | Sys3+182FC | ??? (12)                  |
|   1CE3630   |   2A720E0  | Sys3+18330 | ??? (20)                  |
|   1CE3664   |   2A72114  | Sys3+18364 | Limit Form (8)            |

# Misc

```
//Ability to Pause (0=pause enabled, 1=paused, 2=pause disabled, 3=menu, 4=dying, 5=continue screen)
patch=1,EE,00347E08,extended,0000000P
```

| PS2 Address | PC Address |   Anchor  | Value         |
|:-----------:|:----------:|:---------:|---------------|
|   032DF70   |   09A94B0  | Save+2440 | Munny         |
|   032F210   |   09AA750  | Save+36E0 | Party EXP     |
|   032F8E0   |   09AAE20  | Save+3DB0 | Mickey Points |
|   0330560   |   09ABAA0  | Save+4A30 | Synthesis EXP |
|   0347E08   |   0AB9038  |    ---    | Pause Status  |

Note: Pause Status -> 0=pause enabled, 1=paused, 2=pause disabled, 3=menu, 4=dying, 5=continue screen

# Menu

```
patch=1,EE,1032DECE,extended,0000XXXX
```

XXXX is a bitmask.

| Value | Configuration                    |
|------:|----------------------------------|
|     1 | Items                            |
|     2 | Party                            |
|     4 | Customize                        |
|     8 | Show Full Jiminy's Journal       |
|    10 | "NEXT" in PR Map: Town           |
|    20 | "NEXT" in PR Map: Isla de Muerta |
|    40 | Phil's Training?                 |
|    80 | Hide Struggle Bats in Inventory  |