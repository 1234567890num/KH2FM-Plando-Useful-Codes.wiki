This is the address that edits each enemy's base stats. All changes made here will affect the entire game. See [here](https://raw.githubusercontent.com/1234567890num/KH2FM-Plando-Useful-Codes/main/Default%20Enemy%20Stats.md) for the vanilla values.

| Offset | Type      | Content            |
|:------:|-----------|--------------------|
|    0   | Short     | Enemy ID           |
|    2   | Short     | Level              |
|    4   | Short[32] | Base HP %          |
|   44   | Short     | Damage Cap %%      |
|   46   | Short     | Damage Floor %%    |
|   48   | Short     | Physical Damage %  |
|   4A   | Short     | Fire Damage %      |
|   4C   | Short     | Blizzard Damage %  |
|   4E   | Short     | Thunder Damage %   |
|   50   | Short     | Darkness Damage %  |
|   52   | Short     | Light Damage %     |
|   54   | Short     | Universal Damage % |
|   56   | Short     | Base EXP %         |
|   58   | Int       | ???                |

| PS2 Address | PC Address |   Anchor   | Enemy ID | Object                        |
|:-----------:|:----------:|:----------:|:--------:|-------------------------------|
|   1D119B4   |   2AA0474  | Btl0+2BC34 |    00    | Silver Rock                   |
|   1D11A10   |   2AA04D0  | Btl0+2BC90 |    01    | Emerald Blues                 |
|   1D11A6C   |   2AA052C  | Btl0+2BCEC |    02    | Crimson Jazz                  |
|   1D11AC8   |   2AA0588  | Btl0+2BD48 |    03    | Air Pirate                    |
|   1D11B24   |   2AA05E4  | Btl0+2BDA4 |    04    | Bulky Vendor                  |
|   1D11B80   |   2AA0640  | Btl0+2BE00 |    05    | Fiery Globe                   |
|   1D11BDC   |   2AA069C  | Btl0+2BE5C |    06    | Icy Cube                      |
|   1D11C38   |   2AA06F8  | Btl0+2BEB8 |    07    | Living Bone                   |
|   1D11C94   |   2AA0754  | Btl0+2BF14 |    08    | Wight Knight                  |
|   1D11CF0   |   2AA07B0  | Btl0+2BF70 |    09    | Neoshadow                     |
|   1D11D4C   |   2AA080C  | Btl0+2BFCC |    0A    | Magnum Loader                 |
|   1D11DA8   |   2AA0868  | Btl0+2C028 |    0B    | Morning Star                  |
|   1D11E04   |   2AA08C4  | Btl0+2C084 |    0C    | Tornado Step                  |
|   1D11E60   |   2AA0920  | Btl0+2C0E0 |    0D    | Crescendo                     |
|   1D11EBC   |   2AA097C  | Btl0+2C13C |    0E    | Creeper Plant                 |
|   1D11F18   |   2AA09D8  | Btl0+2C198 |    0F    | Lock                          |
|   1D11F74   |   2AA0A34  | Btl0+2C1F4 |    10    | Shock                         |
|   1D11FD0   |   2AA0A90  | Btl0+2C250 |    11    | Barrel                        |
|   1D1202C   |   2AA0AEC  | Btl0+2C2AC |    12    | Hades                         |
|   1D12088   |   2AA0B48  | Btl0+2C308 |    13    | Cerberus                      |
|   1D120E4   |   2AA0BA4  | Btl0+2C364 |    14    | Hydra                         |
|   1D12140   |   2AA0C00  | Btl0+2C3C0 |    16    | Dark Thorn                    |
|   1D1219C   |   2AA0C5C  | Btl0+2C41C |    17    | Shadow Stalker                |
|   1D121F8   |   2AA0CB8  | Btl0+2C478 |    18    | Possessor                     |
|   1D12254   |   2AA0D14  | Btl0+2C4D4 |    19    | Storm Rider                   |
|   1D122B0   |   2AA0D70  | Btl0+2C530 |    1A    | Pete I                        |
|   1D1230C   |   2AA0DCC  | Btl0+2C58C |    1B    | Gargoyle Knight               |
|   1D12368   |   2AA0E28  | Btl0+2C5E8 |    1C    | Gargoyle Warrior              |
|   1D123C4   |   2AA0E84  | Btl0+2C644 |    1D    | Hercules                      |
|   1D12420   |   2AA0EE0  | Btl0+2C6A0 |    1E    | Megara                        |
|   1D1247C   |   2AA0F3C  | Btl0+2C6FC |    1F    | Shadow Stalker (Chandelier)   |
|   1D124D8   |   2AA0F98  | Btl0+2C758 |    20    | Shadow Stalker (Pillar)       |
|   1D12534   |   2AA0FF4  | Btl0+2C7B4 |    21    | Soldier                       |
|   1D12590   |   2AA1050  | Btl0+2C810 |    22    | Shadow                        |
|   1D125EC   |   2AA10AC  | Btl0+2C86C |    23    | Large Body                    |
|   1D12648   |   2AA1108  | Btl0+2C8C8 |    24    | Armored Knight                |
|   1D126A4   |   2AA1164  | Btl0+2C924 |    25    | Surveillance Robot            |
|   1D12700   |   2AA11C0  | Btl0+2C980 |    26    | Rapid Thruster                |
|   1D1275C   |   2AA121C  | Btl0+2C9DC |    27    | Bolt Tower                    |
|   1D127B8   |   2AA1278  | Btl0+2CA38 |    28    | ???                           |
|   1D12814   |   2AA12D4  | Btl0+2CA94 |    29    | Dusk                          |
|   1D12870   |   2AA1330  | Btl0+2CAF0 |    2A    | ???                           |
|   1D128CC   |   2AA138C  | Btl0+2CB4C |    2B    | ???                           |
|   1D12928   |   2AA13E8  | Btl0+2CBA8 |    2C    | Dragoon                       |
|   1D12984   |   2AA1444  | Btl0+2CC04 |    2D    | Assassin                      |
|   1D129E0   |   2AA14A0  | Btl0+2CC60 |    2E    | Samurai                       |
|   1D12A3C   |   2AA14FC  | Btl0+2CCBC |    2F    | Sniper                        |
|   1D12A98   |   2AA1558  | Btl0+2CD18 |    30    | Dancer                        |
|   1D12AF4   |   2AA15B4  | Btl0+2CD74 |    31    | Berserker                     |
|   1D12B50   |   2AA1610  | Btl0+2CDD0 |    32    | Gambler                       |
|   1D12BAC   |   2AA166C  | Btl0+2CE2C |    33    | Sorcerer                      |
|   1D12C08   |   2AA16C8  | Btl0+2CE88 |    34    | Creeper                       |
|   1D12C64   |   2AA1724  | Btl0+2CEE4 |    35    | Fat Bandit                    |
|   1D12CC0   |   2AA1780  | Btl0+2CF40 |    36    | Trick Ghost                   |
|   1D12D1C   |   2AA17DC  | Btl0+2CF9C |    37    | Rabid Dog                     |
|   1D12D78   |   2AA1838  | Btl0+2CFF8 |    38    | Hook Bat                      |
|   1D12DD4   |   2AA1894  | Btl0+2D054 |    39    | Aeroplane                     |
|   1D12E30   |   2AA18F0  | Btl0+2D0B0 |    3A    | Minute Bomb                   |
|   1D12E8C   |   2AA194C  | Btl0+2D10C |    3B    | Hammer Frame                  |
|   1D12EE8   |   2AA19A8  | Btl0+2D168 |    3C    | Assault Rider                 |
|   1D12F44   |   2AA1A04  | Btl0+2D1C4 |    3D    | Nightwalker                   |
|   1D12FA0   |   2AA1A60  | Btl0+2D220 |    3E    | Fortuneteller                 |
|   1D12FFC   |   2AA1ABC  | Btl0+2D27C |    3F    | Luna Bandit                   |
|   1D13058   |   2AA1B18  | Btl0+2D2D8 |    40    | Hot Rod                       |
|   1D130B4   |   2AA1B74  | Btl0+2D334 |    41    | Cannon Gun                    |
|   1D13110   |   2AA1BD0  | Btl0+2D390 |    42    | Devastator                    |
|   1D1316C   |   2AA1C2C  | Btl0+2D3EC |    43    | Lance Soldier                 |
|   1D131C8   |   2AA1C88  | Btl0+2D448 |    44    | Driller Mole                  |
|   1D13224   |   2AA1CE4  | Btl0+2D4A4 |    45    | ???                           |
|   1D13280   |   2AA1D40  | Btl0+2D500 |    46    | ???                           |
|   1D132DC   |   2AA1D9C  | Btl0+2D55C |    47    | Shan Yu                       |
|   1D13338   |   2AA1DF8  | Btl0+2D5B8 |    48    | Hayabusa                      |
|   1D13394   |   2AA1E54  | Btl0+2D614 |    49    | Beast                         |
|   1D133F0   |   2AA1EB0  | Btl0+2D670 |    4A    | Thresholder                   |
|   1D1344C   |   2AA1F0C  | Btl0+2D6CC |    4B    | Oogie Boogie                  |
|   1D134A8   |   2AA1F68  | Btl0+2D728 |    4E    | Axel II (or Ally)             |
|   1D13504   |   2AA1FC4  | Btl0+2D784 |    4F    | Cornerstone Cage              |
|   1D13560   |   2AA2020  | Btl0+2D7E0 |    50    | Shaman                        |
|   1D135BC   |   2AA207C  | Btl0+2D83C |    51    | Aerial Knocker                |
|   1D13618   |   2AA20D8  | Btl0+2D898 |    54    | ???                           |
|   1D13674   |   2AA2134  | Btl0+2D8F4 |    55    | ???                           |
|   1D136D0   |   2AA2190  | Btl0+2D950 |    56    | Twilight Thorn                |
|   1D1372C   |   2AA21EC  | Btl0+2D9AC |    57    | Xaldin                        |
|   1D13788   |   2AA2248  | Btl0+2DA08 |    58    | Demyx                         |
|   1D137E4   |   2AA22A4  | Btl0+2DA64 |    59    | Luxord                        |
|   1D13840   |   2AA2300  | Btl0+2DAC0 |    5A    | Xemnas                        |
|   1D1389C   |   2AA235C  | Btl0+2DB1C |    5B    | Hyena                         |
|   1D138F8   |   2AA23B8  | Btl0+2DB78 |    5C    | ???                           |
|   1D13954   |   2AA2414  | Btl0+2DBD4 |    5D    | ???                           |
|   1D139B0   |   2AA2470  | Btl0+2DC30 |    5E    | Scar                          |
|   1D13A0C   |   2AA24CC  | Btl0+2DC8C |    5F    | Groundshaker                  |
|   1D13A68   |   2AA2528  | Btl0+2DCE8 |    62    | Illuminator                   |
|   1D13AC4   |   2AA2584  | Btl0+2DD44 |    63    | Barbossa                      |
|   1D13B20   |   2AA25E0  | Btl0+2DDA0 |    64    | Sark                          |
|   1D13B7C   |   2AA263C  | Btl0+2DDFC |    65    | Strafer                       |
|   1D13BD8   |   2AA2698  | Btl0+2DE58 |    66    | Hydra's Head                  |
|   1D13C34   |   2AA26F4  | Btl0+2DEB4 |    67    | Pirate A (Axe)                |
|   1D13C90   |   2AA2750  | Btl0+2DF10 |    68    | Pirate B (Bomb)               |
|   1D13CEC   |   2AA27AC  | Btl0+2DF6C |    69    | Pirate C (Gun)                |
|   1D13D48   |   2AA2808  | Btl0+2DFC8 |    6A    | Hostile Program               |
|   1D13DA4   |   2AA2864  | Btl0+2E024 |    6B    | Lilliput Town                 |
|   1D13E00   |   2AA28C0  | Btl0+2E080 |    6C    | ???                           |
|   1D13E5C   |   2AA291C  | Btl0+2E0DC |    6D    | Palace Gate                   |
|   1D13EB8   |   2AA2978  | Btl0+2E138 |    6E    | Scene of Fire Building        |
|   1D13F14   |   2AA29D4  | Btl0+2E194 |    6F    | Cogsworth                     |
|   1D13F70   |   2AA2A30  | Btl0+2E1F0 |    70    | Minnie                        |
|   1D13FCC   |   2AA2A8C  | Btl0+2E24C |    71    | Past Pete                     |
|   1D14028   |   2AA2AE8  | Btl0+2E2A8 |    72    | Sark (Giant)                  |
|   1D14084   |   2AA2B44  | Btl0+2E304 |    73    | MCP's Walls                   |
|   1D140E0   |   2AA2BA0  | Btl0+2E360 |    77    | Prison Keeper                 |
|   1D1413C   |   2AA2BFC  | Btl0+2E3BC |    78    | The Experiment                |
|   1D14198   |   2AA2C58  | Btl0+2E418 |    79    | Scene of Fire Fire            |
|   1D141F4   |   2AA2CB4  | Btl0+2E474 |    7A    | Volcanic Lord                 |
|   1D14250   |   2AA2D10  | Btl0+2E4D0 |    7B    | Blizzard Lord                 |
|   1D142AC   |   2AA2D6C  | Btl0+2E52C |    7C    | Grim Reaper II                |
|   1D14308   |   2AA2DC8  | Btl0+2E588 |    7D    | ???                           |
|   1D14364   |   2AA2E24  | Btl0+2E5E4 |    7E    | Bookmaster                    |
|   1D143C0   |   2AA2E80  | Btl0+2E640 |    7F    | Boat Pete                     |
|   1D1441C   |   2AA2EDC  | Btl0+2E69C |    80    | Pete II                       |
|   1D14478   |   2AA2F38  | Btl0+2E6F8 |    81    | MCP's Wall Panel              |
|   1D144D4   |   2AA2F94  | Btl0+2E754 |    82    | Riku                          |
|   1D14530   |   2AA2FF0  | Btl0+2E7B0 |    83    | Leon (Ally)                   |
|   1D1458C   |   2AA304C  | Btl0+2E80C |    84    | Demyx's Clone                 |
|   1D145E8   |   2AA30A8  | Btl0+2E868 |    85    | Xigbar                        |
|   1D14644   |   2AA3104  | Btl0+2E8C4 |    86    | Saix                          |
|   1D146A0   |   2AA3160  | Btl0+2E920 |    87    | Seifer (Day 1/Struggle)       |
|   1D146FC   |   2AA31BC  | Btl0+2E97C |    88    | Light Cycle Heartless         |
|   1D14758   |   2AA3218  | Btl0+2E9D8 |    89    | Bees                          |
|   1D147B4   |   2AA3274  | Btl0+2EA34 |    8A    | Genie Jafar                   |
|   1D14810   |   2AA32D0  | Btl0+2EA90 |    8B    | Tifa (Ally)                   |
|   1D1486C   |   2AA332C  | Btl0+2EAEC |    8C    | Sephiroth                     |
|   1D148C8   |   2AA3388  | Btl0+2EB48 |    8D    | MCP                           |
|   1D14924   |   2AA33E4  | Btl0+2EBA4 |    8E    | Cloud (Ally)                  |
|   1D14980   |   2AA3440  | Btl0+2EC00 |    8F    | Yuffie (Ally)                 |
|   1D149DC   |   2AA349C  | Btl0+2EC5C |    90    | ???                           |
|   1D14A38   |   2AA34F8  | Btl0+2ECB8 |    91    | Shadow Roxas                  |
|   1D14A94   |   2AA3554  | Btl0+2ED14 |    92    | Bailey Gate                   |
|   1D14AF0   |   2AA35B0  | Btl0+2ED70 |    93    | Mickey                        |
|   1D14B4C   |   2AA360C  | Btl0+2EDCC |    94    | Axel I                        |
|   1D14BA8   |   2AA3668  | Btl0+2EE28 |    95    | Toy Soldier/Graveyard         |
|   1D14C04   |   2AA36C4  | Btl0+2EE84 |    96    | Hayner                        |
|   1D14C60   |   2AA3720  | Btl0+2EEE0 |    98    | Timon & Pumbaa                |
|   1D14CBC   |   2AA377C  | Btl0+2EF3C |    99    | Core                          |
|   1D14D18   |   2AA37D8  | Btl0+2EF98 |    9A    | Grim Reaper I                 |
|   1D14D74   |   2AA3834  | Btl0+2EFF4 |    9B    | Seifer                        |
|   1D14DD0   |   2AA3890  | Btl0+2F050 |    9D    | Vivi (Struggle)               |
|   1D14E2C   |   2AA38EC  | Btl0+2F0AC |    9E    | Setzer                        |
|   1D14E88   |   2AA3948  | Btl0+2F108 |    A0    | Armor Xemnas                  |
|   1D14EE4   |   2AA39A4  | Btl0+2F164 |    A1    | Luxord's Card                 |
|   1D14F40   |   2AA3A00  | Btl0+2F1C0 |    A2    | Vivi                          |
|   1D14F9C   |   2AA3A5C  | Btl0+2F21C |    A3    | Scar's Ghost                  |
|   1D14FF8   |   2AA3AB8  | Btl0+2F278 |    A8    | Bomb Bell                     |
|   1D15054   |   2AA3B14  | Btl0+2F2D4 |    A9    | Speeder                       |
|   1D150B0   |   2AA3B70  | Btl0+2F330 |    AA    | Spiked Roller                 |
|   1D1510C   |   2AA3BCC  | Btl0+2F38C |    AB    | Dragon Missile                |
|   1D15168   |   2AA3C28  | Btl0+2F3E8 |    AC    | Dragon Xemnas                 |
|   1D151C4   |   2AA3C84  | Btl0+2F444 |    B1    | Hades (Cups)                  |
|   1D15220   |   2AA3CE0  | Btl0+2F4A0 |    B2    | Hercules (Cups)               |
|   1D1527C   |   2AA3D3C  | Btl0+2F4FC |    B3    | Pete (Cups)                   |
|   1D152D8   |   2AA3D98  | Btl0+2F558 |    B4    | Leon (Pain & Panic)           |
|   1D15334   |   2AA3DF4  | Btl0+2F5B4 |    B5    | Cloud (Hades Paradox 25)      |
|   1D15390   |   2AA3E50  | Btl0+2F610 |    B6    | Tifa (Hades Paradox 10)       |
|   1D153EC   |   2AA3EAC  | Btl0+2F66C |    B7    | Yuffie (Pain & Panic)         |
|   1D15448   |   2AA3F08  | Btl0+2F6C8 |    B8    | Leon (Pain & Panic Paradox)   |
|   1D154A4   |   2AA3F64  | Btl0+2F724 |    B9    | Cloud (Hades Paradox 40)      |
|   1D15500   |   2AA3FC0  | Btl0+2F780 |    BA    | Tifa (Hades Paradox 25)       |
|   1D1555C   |   2AA401C  | Btl0+2F7DC |    BB    | Yuffie (Pain & Panic Paradox) |
|   1D155B8   |   2AA4078  | Btl0+2F838 |    BC    | Leon (Hades Paradox 40)       |
|   1D15614   |   2AA40D4  | Btl0+2F894 |    BD    | Cloud (Hades Paradox 49)      |
|   1D15670   |   2AA4130  | Btl0+2F8F0 |    BE    | Tifa (Hades Paradox 49)       |
|   1D156CC   |   2AA418C  | Btl0+2F94C |    BF    | Yuffie (Hades Paradox 10)     |
|   1D15728   |   2AA41E8  | Btl0+2F9A8 |    C0    | Leon (Hades Paradox 49)       |
|   1D15784   |   2AA4244  | Btl0+2FA04 |    C3    | Yuffie (Hades Paradox 49)     |
|   1D157E0   |   2AA42A0  | Btl0+2FA60 |    C4    | Hades (Hades Paradox 50)      |
|   1D1583C   |   2AA42FC  | Btl0+2FABC |    C5    | Volcanic Lord (Hades Paradox) |
|   1D15898   |   2AA4358  | Btl0+2FB18 |    C6    | Blizzard Lord (Hades Paradox) |
|   1D158F4   |   2AA43B4  | Btl0+2FB74 |    C7    | Cerberus (Cups)               |
|   1D15950   |   2AA4410  | Btl0+2FBD0 |    C8    | Vexen                         |
|   1D159AC   |   2AA446C  | Btl0+2FC2C |    C9    | Mushroom I                    |
|   1D15A08   |   2AA44C8  | Btl0+2FC88 |    CA    | Mushroom II                   |
|   1D15A64   |   2AA4524  | Btl0+2FCE4 |    CB    | Mushroom III                  |
|   1D15AC0   |   2AA4580  | Btl0+2FD40 |    CD    | Mushroom V                    |
|   1D15B1C   |   2AA45DC  | Btl0+2FD9C |    CE    | Mushroom VI                   |
|   1D15B78   |   2AA4638  | Btl0+2FDF8 |    CF    | Mushroom VII                  |
|   1D15BD4   |   2AA4694  | Btl0+2FE54 |    D0    | Mushroom VIII                 |
|   1D15C30   |   2AA46F0  | Btl0+2FEB0 |    D1    | Mushroom IX                   |
|   1D15C8C   |   2AA474C  | Btl0+2FF0C |    D2    | Mushroom X                    |
|   1D15CE8   |   2AA47A8  | Btl0+2FF68 |    D3    | Mushroom XI                   |
|   1D15D44   |   2AA4804  | Btl0+2FFC4 |    D4    | Mushroom XII                  |
|   1D15DA0   |   2AA4860  | Btl0+30020 |    D5    | Roxas                         |
|   1D15DFC   |   2AA48BC  | Btl0+3007C |    D6    | Lexaeus                       |
|   1D15E58   |   2AA4918  | Btl0+300D8 |    D7    | Marluxia                      |
|   1D15EB4   |   2AA4974  | Btl0+30134 |    D8    | Larxene                       |
|   1D15F10   |   2AA49D0  | Btl0+30190 |    D9    | Zexion                        |
|   1D15F6C   |   2AA4A2C  | Btl0+301EC |    DA    | Anti Sora I                   |
|   1D15FC8   |   2AA4A88  | Btl0+30248 |    DB    | Anti Sora II                  |
|   1D16024   |   2AA4AE4  | Btl0+302A4 |    DC    | Anti Sora III                 |
|   1D16080   |   2AA4B40  | Btl0+30300 |    DD    | Anti Sora IV                  |
|   1D160DC   |   2AA4B9C  | Btl0+3035C |    DE    | Anti Sora V                   |
|   1D16138   |   2AA4BF8  | Btl0+303B8 |    DF    | Zexion's Book (Enemy)         |
|   1D16194   |   2AA4C54  | Btl0+30414 |    E0    | Zexion's Book (Party)         |
|   1D161F0   |   2AA4CB0  | Btl0+30470 |    E1    | Beffudler                     |
|   1D1624C   |   2AA4D0C  | Btl0+304CC |    E2    | Camo Cannon                   |
|   1D162A8   |   2AA4D68  | Btl0+30528 |    E3    | Aerial Viking                 |
|   1D16304   |   2AA4DC4  | Btl0+30584 |    E4    | Aerial Champ                  |
|   1D16360   |   2AA4E20  | Btl0+305E0 |    E5    | Spring Metal                  |
|   1D163BC   |   2AA4E7C  | Btl0+3063C |    E6    | Runemaster                    |
|   1D16418   |   2AA4ED8  | Btl0+30698 |    E7    | Magic Phantom                 |
|   1D16474   |   2AA4F34  | Btl0+306F4 |    E8    | Iron Hammer                   |
|   1D164D0   |   2AA4F90  | Btl0+30750 |    E9    | Lance Warrior                 |
|   1D1652C   |   2AA4FEC  | Btl0+307AC |    EA    | Necromancer                   |
|   1D16588   |   2AA5048  | Btl0+30808 |    EB    | Mad Ride                      |
|   1D165E4   |   2AA50A4  | Btl0+30864 |    EC    | Reckless                      |
|   1D16640   |   2AA5100  | Btl0+308C0 |    ED    | CoR Stalactite                |
|   1D1669C   |   2AA515C  | Btl0+3091C |    EE    | CoR Valve                     |
|   1D166F8   |   2AA51B8  | Btl0+30978 |    EF    | Data Xemnas                   |
|   1D16754   |   2AA5214  | Btl0+309D4 |    F0    | Data Demyx                    |
|   1D167B0   |   2AA5270  | Btl0+30A30 |    F1    | Data Demyx's Clone            |
|   1D1680C   |   2AA52CC  | Btl0+30A8C |    F2    | Data Roxas                    |
|   1D16868   |   2AA5328  | Btl0+30AE8 |    F3    | Data Luxord                   |
|   1D168C4   |   2AA5384  | Btl0+30B44 |    F4    | Terra                         |
|   1D16920   |   2AA53E0  | Btl0+30BA0 |    F5    | Data Axel                     |
|   1D1697C   |   2AA543C  | Btl0+30BFC |    F6    | Data Xaldin                   |
|   1D169D8   |   2AA5498  | Btl0+30C58 |    F7    | ???                           |
|   1D16A34   |   2AA54F4  | Btl0+30CB4 |    F8    | ???                           |
|   1D16A90   |   2AA5550  | Btl0+30D10 |    F9    | ???                           |
|   1D16AEC   |   2AA55AC  | Btl0+30D6C |    FB    | Mushroom IV                   |
|   1D16B48   |   2AA5608  | Btl0+30DC8 |    FC    | Data Xigbar                   |
|   1D16BA4   |   2AA5664  | Btl0+30E24 |    FD    | Data Saix                     |

Notes:
- Enemy ID is only used in this page. It's different from UCM or Fight ID.
- The formula for HP and EXP is <img src="https://render.githubusercontent.com/render/math?math=\text{Listed Base}\times\text{Level Multiplier}"> rounded up. Don't forget that the value listed are all in percentages.
- The formula for Damage Floor & Ceiling is <img src="https://render.githubusercontent.com/render/math?math=\text{Listed Base}\times\text{Max HP}">. This value is then compared to <img src="https://render.githubusercontent.com/render/math?math=\text{Attacker's Strength}-\text{Enemy's Defense}">. Don't forget that the value listed are all in squared percentages.
- The damage % here are all in short while it's listed as bytes in the [slots](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Unit-Stat-Slots). It is untested how it will break things if you use the 2nd byte.