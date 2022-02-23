Notes:
- Some UCM has several sub-objects. The offset for these are 0x20 and 0x24 for each sublevel.
- Some UCM are the hitboxes for map objects, thus they are invisible when loaded somewhere else. Sometimes this applies even when there's no explicit "Invisible" indication.
- Things might not work properly and this list might not be 100% correct. Experimentation might be required and feedback are welcome.

| UCM | Object                                                | Filename                    |
|-----|-------------------------------------------------------|-----------------------------|
| 000 | Nothing                                               |                             |
| 001 | (Enemy) Fat Bandit                                    | M_EX060                     |
| 002 | (Enemy) Trick Ghost                                   | M_EX500                     |
| 003 | (Enemy) Rabid Dog                                     | M_EX510                     |
| 004 | (Enemy) Hook Bat                                      | M_EX520                     |
| 005 | (Enemy) Bookmaster                                    | M_EX530                     |
| 006 | (Enemy) Aeroplane                                     | M_EX540                     |
| 007 | (Enemy) Minute Bomb                                   | M_EX550                     |
| 008 | (Enemy) Hammer Frame                                  | M_EX560                     |
| 009 | (Enemy) Assault Rider                                 | M_EX570                     |
| 00A | (Enemy) Nightwalker                                   | M_EX580                     |
| 00B | (Enemy) Fortuneteller                                 | M_EX620                     |
| 00C | (Enemy) Luna Bandit                                   | M_EX630                     |
| 00D | (Enemy) Hot Rod                                       | M_EX640                     |
| 00E | (Enemy) Cannon Gun                                    | M_EX650                     |
| 00F | (Enemy) Living Bone                                   | M_EX670                     |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - With Shaman, Without Head                |                             |
|     | <ul><li>02 - With Shaman & Head                       |                             |
| 010 | (Enemy) Devastator                                    | M_EX680                     |
| 011 | (Enemy) Lance Soldier                                 | M_EX690                     |
| 012 | (Enemy) Driller Mole                                  | M_EX700                     |
| 013 | (Enemy) Shaman                                        | M_EX720                     |
| 014 | (Enemy) Aerial Knocker                                | M_EX780                     |
| 015 | (Boss) Shan Yu                                        | B_MU100                     |
| 016 | (Boss) Hayabusa                                       | B_MU110                     |
| 017 | (Object) Underworld Standing Torch                    | F_HE000                     |
| 018 | (Object) Underworld Blue Fire Barrier                 | F_HE010                     |
| 019 | (Object) Underworld Mist Sphere                       | F_HE110                     |
| 01A | (Object) Beast's Castle Armor 1 (Invisible)           | F_BB040                     |
| 01B | (Object) Beast's Castle Armor 2 (Invisible)           | F_BB070                     |
| 01E | (Object) Lilliput Tower                               | F_WI060                     |
| 01F | (Partner) Cogsworth                                   | N_BB050_BTL                 |
| 020 | (Partner) Lumiere                                     | N_BB060_BTL                 |
| 021 | (Partner) Mrs. Potts                                  | N_BB070_BTL                 |
| 022 | (Partner) The Wardrobe                                | N_BB080_BTL                 |
| 023 | (Partner) ???                                         | F_BB000                     |
| 024 | (Partner) ???                                         | F_BB010                     |
| 025 | (Partner) ???                                         | F_BB020                     |
| 026 | (Partner) ???                                         | F_BB030                     |
| 027 | (NPC) Hercules                                        | N_HE010_ISHI_1              |
| 035 | (Object) Megara Seal                                  | F_HE610                     |
| 036 | (Object) Coliseum Gold Door                           | F_HE500                     |
| 037 | (Object) Coliseum Brown Door                          | F_HE510                     |
| 038 | (Object) Underworld Blue Door                         | F_HE520                     |
| 039 | (Object) Hades' Room's Door                           | F_HE530                     |
| 03A | (Object) Underdrome Seal                              | F_HE580                     |
| 03B | (Object) Olympus Stone                                | F_HE590                     |
| 03C | (Object) Pain & Panic Cup Trophy                      | F_HE760                     |
| 047 | (Enemy) Silver Rock                                   | M_EX110                     |
| 048 | (Enemy) Emerald Blues                                 | M_EX120                     |
| 049 | (Enemy) Crimson Jazz                                  | M_EX130                     |
| 04A | (Enemy) Air Pirate                                    | M_EX210                     |
| 04B | (Enemy) Bulky Vendor                                  | M_EX590                     |
| 04C | (Enemy) Fiery Globe                                   | M_AL020_FIRE                |
| 04D | (Enemy) Icy Cube                                      | M_AL020_ICEE                |
| 051 | (Boss) Axel II                                        | B_EX110                     |
| 054 | (Player) Sora                                         | P_EX100                     |
| 055 | (Player) Sora (Valor Form)                            | P_EX100_BTLF                |
| 056 | (Player) Sora (Wisdom Form)                           | P_EX100_MAGF                |
| 057 | (Player) Sora (Master Form)                           | P_EX100_TRIF                |
| 058 | (Player) Sora (Final Form)                            | P_EX100_ULTF                |
| 059 | (Player) Sora (Anti Form)                             | P_EX100_HTLF                |
| 05A | (Player) Roxas                                        | P_EX110                     |
| 05B | (Player) Mickey (Coat)                                | P_EX200                     |
| 05C | (Party) Donald                                        | P_EX020                     |
| 05D | (Party) Goofy                                         | P_EX030                     |
| 05E | (Party) Beast                                         | P_BB000                     |
| 05F | (Party) Jack Skellington (Halloween Town)             | P_NM00                      |
| 060 | (Party) Jack Skellington (Christmas Town)             | P_NM000_SANTA               |
| 061 | (Party) Simba                                         | P_LK000                     |
| 062 | (Party) Aladdin                                       | P_AL000                     |
| 063 | (Party) Mulan                                         | P_MU000                     |
| 064 | (Party) Ping                                          | P_MU010                     |
| 065 | (Party) Auron                                         | P_HE000                     |
| 066 | (Party) Jack Sparrow                                  | P_CA000                     |
| 067 | (Weapon) Kingdom Key                                  | W_EX010                     |
| 068 | (Weapon) Oathkeeper                                   | W_EX010_10                  |
| 069 | (Weapon) Oblivion                                     | W_EX010_20                  |
| 06A | (Weapon) Detection Saber                              | W_EX010_Y0                  |
| 06B | (Weapon) Edge of Ultima                               | W_EX010_Z0                  |
| 06C | (Weapon) Mage's Staff                                 | W_EX020                     |
| 06D | (Weapon) Knight's Shield                              | W_EX030                     |
| 06E | (Weapon) Test the King                                | W_EX030_Z0                  |
| 06F | (Weapon) Scimitar                                     | W_AL000                     |
| 070 | (Weapon) Battlefields of War                          | W_HE000                     |
| 071 | (Weapon) Sword of the Ancestor                        | W_MU000                     |
| 072 | (Weapon) Mushu                                        | N_MU080_PLY                 |
| 073 | (Weapon) Skill and Crossbones                         | W_CA000                     |
| 074 | (Weapon) Kingdom Key D                                | W_EX200                     |
| 075 | (Weapon) Beast's Claw (Invisible)                     | W_BB000                     |
| 076 | (Enemy) Wight Knight                                  | M_EX200                     |
| 077 | (Enemy) Wight Knight (Halloween Town)                 | M_EX200_NM                  |
| 078 | (Enemy) Neoshadow                                     | M_EX420                     |
| 079 | (Enemy) Magnum Loader                                 | M_EX600                     |
| 07A | (Enemy) Morning Star                                  | M_EX710                     |
| 07B | (Enemy) Tornado Step                                  | M_EX730                     |
| 07C | (Enemy) Crescendo                                     | M_EX740                     |
| 07D | (Enemy) Creeper Plant                                 | M_EX750                     |
| 07E | (Boss) Oogie Boogie                                   | B_NM000                     |
|     | <ul><li>00 - Stunned                                  |                             |
|     | <ul><li>01 - Active                                   |                             |
| 07F | (Boss) Lock                                           | N_NM050_BTL                 |
| 080 | (Boss) Shock                                          | N_NM060_BTL                 |
| 081 | (Boss) Barrel                                         | N_NM070_BTL                 |
| 082 | (NPC) Carpet                                          | N_AL010_MATSU               |
| 087 | (NPC) Genie                                           | N_AL050_MATSU               |
| 088 | (NPC) Aladdin                                         | H_AL010_MATSU               |
| 089 | (NPC) Jafar                                           | N_AL070_MATSU               |
| 08A | (NPC) Jafar                                           | H_AL020_MATSU               |
| 08E | (NPC) Bandit (KH I)                                   | M_EX090_MATSU               |
| 08F | (Object) Box                                          | F_AL510_MATSU               |
| 090 | (Object) Wagon                                        | F_AL530_MATSU               |
| 091 | (Object) Ruby Egg                                     | F_AL550_MATSU               |
| 092 | (Object) Genie Jafar's Lamp's Box Lid                 | F_AL580_MATSU               |
| 093 | (Object) Ruby Egg Holder Statue                       | F_AL600_MATSU               |
| 094 | (Object) Chasm of Challenges Stairs                   | F_AL610_MATSU               |
| 095 | (Object) Treasure Room Door                           | F_AL620_MATSU               |
| 096 | (Object) Red Pot                                      | F_AL630_MATSU               |
| 097 | (Object) Genie Jafar's Magic Lamp                     | F_AL640_MATSU               |
| 098 | (Object) Agrabah Roof                                 | F_AL650_MATSU               |
| 099 | (Object) Brown Pot                                    | F_AL660_MATSU               |
| 09A | (Object) The Peddler's Store Curtain                  | F_AL670_MATSU               |
| 09B | (Object) Abu Escort Goal Statue                       | F_AL680_MATSU               |
| 09C | (Object) Abu Escort Gem                               | F_AL690_MATSU               |
| 09D | (Object) Guardian Statue                              | F_AL700_MATSU               |
| 09E | (Object) Guardian Statue (Brown)                      | F_AL001_MATSU               |
| 09F | (NPC) Attina (Ariel's Orange Sister)                  | N_LM120_MATSU               |
| 0A0 | (NPC) Andrina (Ariel's Violet Sister)                 | N_LM130_MATSU               |
| 0A1 | (NPC) Yellow Fish with Trumpet                        | N_LM140_MATSU               |
| 0A2 | (NPC) Stingray with Starfish                          | N_LM150_MATSU               |
| 0A3 | (NPC) Octopus with Bongos                             | N_LM160_MATSU               |
| 0A4 | (NPC) Snail                                           | N_LM170_MATSU               |
| 0A5 | (NPC) Snail with Trumpet                              | N_LM180_MATSU               |
| 0A6 | (NPC) Jellyfish                                       | N_LM190_MATSU               |
| 0A7 | (NPC) Blue Fish with Saxophone                        | N_LM200_MATSU               |
| 0A8 | (NPC) Glut (Shark)                                    | N_LM090_MATSU               |
| 0B0 | (NPC) Zero (Jack's Dog)                               | N_NM030_MATSU               |
| 0B5 | (NPC) Bathtub                                         | N_NM080_MATSU               |
| 0B7 | (NPC) Sora (Attackable)                               | P_EX100_NPC                 |
| 0B9 | (NPC) Donald (Attackable)                             | P_EX020_ANGRY_NPC           |
| 0C8 | (NPC) Sora (Valor Form)                               | H_EX500_BTLF                |
| 0C9 | (NPC) DiZ                                             | H_EX530                     |
| 0CA | (NPC) Mickey (Coat)                                   | H_EX560                     |
| 0CB | (NPC) Pete                                            | H_EX590                     |
| 0CC | (NPC) Hercules                                        | H_HE010                     |
| 0CD | (NPC) Megara                                          | H_HE020                     |
| 0CE | (NPC) Auron                                           | H_HE030                     |
| 0CF | (NPC) Hades                                           | H_HE040                     |
| 0D0 | (NPC) Beast                                           | H_BB010                     |
| 0D1 | (NPC) Belle                                           | H_BB030                     |
| 0D2 | (NPC) Genie                                           | H_AL030                     |
| 0D3 | (NPC) Jasmine                                         | H_AL040                     |
| 0D4 | (NPC) Shang                                           | H_MU010                     |
| 0D5 | (NPC) Mulan                                           | H_MU020                     |
| 0D6 | (NPC) Ping                                            | H_MU030                     |
| 0D7 | (NPC) Mushu                                           | H_MU040                     |
| 0D8 | (NPC) Jack Skellington (Christmas Town)               | H_NM020                     |
| 0D9 | (NPC) Jack Sparrow                                    | H_CA010                     |
| 0DA | (NPC) Behemoth (KH I) (New Recolor)                   | M_EX310_NPC                 |
| 0DB | (NPC) Wyvern (KH I)                                   | M_EX320_NPC                 |
| 0DC | (NPC) Armored Knight                                  | M_EX760_NPC                 |
| 0DD | (NPC) Surveillance Robot                              | M_EX770_NPC                 |
| 0DE | (Object) Sketchbook                                   | F_EX510                     |
| 0DF | (Object) Red Crayon                                   | F_EX520                     |
| 0E0 | (Object) Namine Doll                                  | F_EX540                     |
| 0E1 | (Object) Struggle Trophy                              | F_EX500                     |
| 0E2 | (Object) Struggle Trophy's Red Marble                 | F_EX550                     |
| 0E3 | (Object) Struggle Trophy's Blue Marble                | F_EX551                     |
| 0E4 | (Object) Struggle Trophy's Yellow Marble              | F_EX552                     |
| 0E5 | (Object) Struggle Trophy's Green Marble               | F_EX553                     |
| 0E6 | (Object) Sunset Terrace Train                         | F_EX560                     |
| 0E7 | (Object) !!!                                          | F_EX570                     |
| 0EC | (NPC) Kairi (School Uniform)                          | N_EX550                     |
| 0ED | (NPC) DiZ                                             | N_EX630                     |
| 0EE | (NPC) Organization XIII (Hooded)                      | N_EX750                     |
| 0EF | (NPC) Pete                                            | N_EX760                     |
| 0F0 | (NPC) Organization XIII (Hooded)                      | N_ZZ010                     |
| 103 | (NPC) Sora (KH I)                                     | H_ZZ010                     |
| 104 | (NPC) Donald                                          | H_ZZ020                     |
| 105 | (NPC) Goofy                                           | H_ZZ030                     |
| 106 | (NPC) Donald (KH CoM)                                 | H_ZZ040                     |
| 107 | (NPC) Goofy (KH CoM)                                  | H_ZZ050                     |
| 108 | (NPC) Sora                                            | H_EX500                     |
| 109 | (NPC) Sora (Halloween Town)                           | H_EX501                     |
| 10A | (NPC) Axel                                            | H_EX520                     |
| 11A | (NPC) Shang                                           | N_MU010_QSATO               |
| 11B | (NPC) Yao                                             | N_MU020_QSATO               |
| 11C | (NPC) Chien Po                                        | N_MU030_QSATO               |
| 11D | (NPC) Ling                                            | N_MU040_QSATO               |
| 11E | (NPC) The Emperor of China                            | N_MU050_QSATO               |
| 11F | (NPC) Chinese Soldier (Sword)                         | N_MU060_QSATO               |
| 120 | (NPC) Chinese Soldier (Spear)                         | N_MU070_QSATO               |
| 121 | (NPC) Mushu                                           | N_MU080_QSATO               |
| 122 | (NPC) Mushu's Shadow                                  | N_MU090_QSATO               |
| 123 | (Object) Firework Head                                | F_MU510                     |
| 124 | (Object) Firework Stick                               | F_MU520                     |
| 125 | (Object) Shan Yu's Sword                              | F_MU550                     |
| 126 | (Object) Palace Gate                                  | F_MU560                     |
| 127 | (NPC) Shang                                           | N_MU010_QSATO_2             |
| 128 | (NPC) Auron                                           | P_HE000_NPC_QSATO           |
| 129 | (NPC Weapon) Battlefields of War                      | W_HE000_NPC_QSATO           |
| 12A | (NPC) Hades                                           | B_HE_NPC_QSATO              |
| 12D | (Enemy) Soldier                                       | M_EX010                     |
| 12E | (Enemy) Shadow                                        | M_EX020                     |
| 12F | (Enemy) Large Body                                    | M_EX050                     |
| 130 | (Enemy) Rapid Thruster                                | M_EX660                     |
| 131 | (Enemy) Armored Knight                                | M_EX760                     |
| 132 | (Enemy) Surveillance Robot                            | M_EX770                     |
| 133 | (Large Boss) Twilight Thorn                           | B_EX100                     |
| 134 | (Large Enemy) Dragoon                                 | M_EX890                     |
| 135 | (Enemy) Assassin                                      | M_EX900                     |
| 136 | (Enemy) Samurai                                       | M_EX910                     |
| 137 | (Enemy) Sniper                                        | M_EX920                     |
| 138 | (Enemy) Dancer                                        | M_EX930                     |
| 139 | (Large Enemy) Berserker                               | M_EX940                     |
| 13A | (Enemy) Gambler                                       | M_EX950                     |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - Darkness                                 |                             |
| 13B | (Enemy) Sorcerer (Doesn't Attack)                     | M_EX960                     |
| 13C | (Enemy) Sorcerer (Normal)                             | M_EX870                     |
| 13D | (Enemy) Creeper                                       | M_EX880                     |
| 13E | (Enemy) Dusk                                          | M_EX990                     |
| 13F | (Object) Reaction Command Trigger                     | F_EX000                     |
| 140 | (Treasure) Small Chest (Normal)                       | F_EX030                     |
| 141 | (Treasure) Small Chest (Beast's Castle)               | F_EX030_BB                  |
| 142 | (Treasure) Small Chest (Olympus Coliseum)             | F_EX030_HE                  |
| 143 | (Treasure) Small Chest (Space Paranoids)              | F_EX030_TR                  |
| 144 | (Treasure) Large Chest (Normal)                       | F_EX040                     |
| 145 | (Treasure) Large Chest (Space Paranoids)              | F_EX040_TR                  |
| 146 | (Object) Guardian Statue (Moving)                     | F_AL000                     |
| 147 | (Object) ???                                          | F_AL010                     |
| 148 | (Object) Chasm of Challenge Sign                      | F_AL020                     |
| 149 | (Object) Treasure Box                                 | F_AL040                     |
| 14A | (Partner) Abu                                         | N_AL090_BTL                 |
| 14B | (Object) Destructable Rock Wall 1                     | F_MU000                     |
| 14C | (Object) Destructable Rock Wall 2                     | F_MU010                     |
| 14D | (Object) Destructable Rock Wall 3                     | F_MU020                     |
| 14E | (Object) Firework (Sticks)                            | F_MU040                     |
| 14F | (Object) Firework (Rocket)                            | F_MU050                     |
| 150 | (Object) Drive Orb Wagon                              | F_MU060                     |
| 151 | (Game Object) Windrift                                | F_MU070                     |
| 152 | (Object) Small Tent (Invisible)                       | F_MU080                     |
| 153 | (Object) Big Tent (Invisible)                         | F_MU090                     |
| 154 | (Object) Tall Tent (Invisible)                        | F_MU100                     |
| 155 | (Object) Shang's Tent (Invisible)                     | F_MU100_SHANG               |
| 156 | (Object) Watchtower (Invisible)                       | F_MU100_TOWER               |
| 158 | (Enemy) Small White Fire                              | F_WI000                     |
| 159 | (Enemy) Big White Fire                                | F_WI010                     |
| 15C | (Boss) Genie Jafar                                    | B_AL020                     |
| 15D | (Boss) Hades (Hades' Chamber)                         | B_HE030_PART                |
| 15E | (Boss) Hades                                          | B_HE030                     |
|     | <ul><li>00 - 2nd Visit                                |                             |
|     | <ul><li>01 - Hades Paradox Cup                        |                             |
| 15F | (Large Boss) Cerberus                                 | B_HE020                     |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - Cups                                     |                             |
| 160 | (Large Boss) Hydra                                    | B_HE100                     |
| 161 | (Boss) Thresholder                                    | B_BB100                     |
| 162 | (Boss) Dark Thorn                                     | B_BB110                     |
| 163 | (Boss) Shadow Stalker                                 | B_BB120                     |
| 164 | (Boss) Possessor                                      | B_BB130                     |
| 165 | (Large Boss) Storm Rider                              | B_MU120                     |
| 166 | (Enemy) Illuminator                                   | B_CA000                     |
| 167 | (Boss) Pete II                                        | N_EX760_BTL                 |
| 168 | (Partner) Carpet                                      | N_AL010_BTL                 |
| 169 | (Partner) Auron (Dead)                                | P_HE000_BTL                 |
| 16A | (Partner) Hercules                                    | N_HE010_BTL                 |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - With Aura Sphere                         |                             |
|     | <ul><li>63 - Without Aura Guard                       |                             |
| 16B | (Partner) Pegasus                                     | N_HE040_BTL                 |
| 16C | (Partner) Phil                                        | N_HE020_BTL                 |
| 16D | (Partner) Megara                                      | N_HE030_BTL                 |
| 16E | (Partner) Megara (Enchained)                          | N_HE030_BTL_DEF             |
| 16F | (Enemy) Gargoyle Knight                               | M_BB010_SWORD               |
| 170 | (Enemy) Gargoyle Warrior                              | M_BB010_AX                  |
| 171 | (Game Object) Boulder 1 (Cave of the Dead Entrance)   | F_HE020_A1                  |
| 172 | (Game Object) Boulder 1 (Underworld Caverns)          | F_HE020_B1                  |
| 173 | (Game Object) Boulder 2 (Cave of the Dead Entrance)   | F_HE020_A2                  |
| 174 | (Game Object) Boulder 2 (Underworld Caverns)          | F_HE020_B2                  |
| 179 | (Object) Unicorn Head Pillar                          | F_NM040_00                  |
| 17A | (Object) The Scream Pillar                            | F_NM040_10                  |
| 17B | (Object) The Scream Gravestone                        | F_NM050                     |
| 17C | (Object) Merry-Go-Round                               | F_NM070                     |
| 182 | (Object) Coliseum Statue Sword                        | F_HE040                     |
| 183 | (Object) Coliseum Statue Head                         | F_HE090                     |
| 185 | (NPC) Beast (Ball Outfit)                             | N_BB020_TSURU               |
| 186 | (NPC) Belle                                           | N_BB010_TSURU               |
| 187 | (NPC) Belle (Ball Outfit)                             | N_BB090_TSURU               |
| 188 | (NPC) Cogsworth                                       | N_BB050_TSURU               |
| 189 | (NPC) Lumiere                                         | N_BB060_TSURU               |
| 18A | (NPC) Mrs. Potts                                      | N_BB070_TSURU               |
| 18B | (NPC) Chip                                            | N_BB040_TSURU               |
| 18C | (NPC) Wardrobe                                        | N_BB080_TSURU               |
| 18D | (NPC) Wardrobe (Inanimate)                            | N_BB080_TSURU1              |
| 18E | (NPC) Organization XIII (Hooded)                      | N_ZZ020_TSURU               |
| 18F | (NPC) Beast (Human)                                   | N_BB030_TSURU               |
| 190 | (NPC) Thresholder Door                                | B_BB100_TSURU               |
| 191 | (NPC) Beast                                           | H_BB010_TSURU               |
| 192 | (NPC) Belle                                           | H_BB030_TSURU               |
| 193 | (NPC) Cogsworth                                       | H_BB050_TSURU               |
| 194 | (NPC) Lumiere                                         | H_BB060_TSURU               |
| 195 | (NPC) Mrs. Potts                                      | H_BB070_TSURU               |
| 196 | (NPC) Rose Container Glass                            | F_BB530                     |
| 197 | (NPC) Knight Armor 1                                  | F_BB550                     |
| 198 | (NPC) Knight Armor 2                                  | F_BB550_TSURU1              |
| 199 | (NPC) Knight Armor 3                                  | F_BB550_TSURU2              |
| 19A | (NPC) Knight Armor 4                                  | F_BB560                     |
| 19B | (NPC) Beast's Castle Courtyard Door                   | F_BB570                     |
| 19C | (NPC) Parlor Door                                     | F_BB580                     |
| 19D | (NPC) Belle's Room Door                               | F_BB590                     |
| 19E | (NPC) Ballroom's Garden Door                          | F_BB630                     |
| 19F | (NPC) Bridge Door                                     | F_BB640                     |
| 1A0 | (NPC) Secret Passage Door                             | F_BB660                     |
| 1A1 | (NPC) Pyramid                                         | F_BB700                     |
| 1A2 | (NPC) 1000 Heartless Battlefront                      | N_HB500_TSURU               |
| 1A3 | (NPC) 1000 Heartless Battlefront (2D)                 | N_HB510_TSURU               |
| 1A4 | (NPC) 1000 Heartless Battlefront (T-Pose)             | N_HB520_TSURU               |
| 1A5 | (NPC) Boy                                             | N_EX650_TSURU               |
| 1A6 | (NPC) Old Woman 1                                     | N_EX660_TSURU               |
| 1A7 | (NPC) Girl                                            | N_EX670_TSURU               |
| 1A8 | (NPC) Man 1                                           | N_EX680A_TSURU              |
| 1A9 | (NPC) Man 2                                           | N_EX680B_TSURU              |
| 1AA | (NPC) Woman 1                                         | N_EX690A_TSURU              |
| 1AB | (NPC) Woman 2                                         | N_EX690B_TSURU              |
| 1AC | (NPC) Old Woman 2                                     | N_EX710_TSURU               |
| 1AD | (NPC) Old Man                                         | N_EX810_TSURU               |
| 1AE | (NPC) Marluxia                                        | N_CM000                     |
| 1AF | (NPC) Larxene                                         | N_CM010                     |
| 1B0 | (NPC) Lexaeus                                         | N_CM020                     |
| 1B1 | (NPC) Zexion                                          | N_CM030                     |
| 1B2 | (NPC) Vexen                                           | N_CM040                     |
| 1B3 | (NPC) Namine                                          | N_CM050                     |
| 1B4 | (NPC) Marluxia                                        | H_CM000                     |
| 1B5 | (NPC) Lexaeus                                         | H_CM020                     |
| 1B6 | (NPC) Vexen                                           | H_CM040                     |
| 1B7 | (NPC) Namine                                          | H_CM050_TSURU               |
| 1B8 | (NPC) Riku (KH I) (Coat)                              | H_CM060                     |
| 1B9 | (NPC) Riku (KH I)                                     | H_CM070                     |
| 1BA | (NPC) Kairi (KH I)                                    | H_CM080                     |
| 1BB | (NPC) Leon (KH I)                                     | N_CM060_TSURU               |
| 1BC | (NPC) Yuffie (KH I)                                   | N_CM070_TSURU               |
| 1BD | (NPC) Aerith (KH I)                                   | N_CM080_TSURU               |
| 1BE | (NPC) Cid (KH I)                                      | N_CM090_TSURU               |
| 1BF | (NPC) Tidus (KH I)                                    | N_CM100_TSURU               |
| 1C0 | (NPC) Selphie (KH I)                                  | N_CM110_TSURU               |
| 1C1 | (NPC) Wakka (KH I)                                    | N_CM120_TSURU               |
| 1C2 | (NPC) Namine's Charm                                  | F_CM510                     |
| 1C3 | (NPC) Kairi's Charm                                   | F_CM520                     |
| 1C4 | (Object) Space Paranoid Terminal Screen               | F_TR010                     |
| 236 | (Player) Playable Character                           | PLAYER                      |
| 237 | (Party) Party Member 1                                | PARTY 1                     |
| 238 | (Party) Party Member 2                                | PARTY 2                     |
| 239 | (Save Point) Save Point (with World Map Option)       | WORLD_POINT                 |
| 23A | (Save Point) Save Point (without World Map Option)    | SAVE_POINT                  |
| 23B | (NPC) Sora (Dummy)                                    | ACTOR_SORA                  |
| 23C | (NPC) Sora (Dummy)                                    | ACTOR_SORA_H                |
| 23D | (NPC Weapon) Sora's Equipped Weapon                   | SORA_WEAPON_R               |
| 23E | (NPC Weapon) Oathkeeper                               | SORA_WEAPON_BTLF            |
| 23F | (NPC Weapon) Donald's Equipped Weapon                 | DONALD_WEAPON               |
| 240 | (NPC Weapon) Goofy's Equipped Weapon                  | GOOFY_WEAPON                |
| 279 | (Object) Railing                                      | F_NM610_ISHIDA              |
| 27A | (Object) Doll                                         | F_NM550_ISHIDA              |
| 27B | (Object) Scrolls                                      | F_NM640_ISHIDA              |
| 27C | (Object) Santa's List                                 | F_NM660_ISHIDA              |
| 27D | (Object) Bear Trap                                    | F_NM670_ISHIDA              |
| 27E | (Object) Teddy Bear                                   | F_NM700_ISHIDA              |
| 27F | (Object) Toy Ship                                     | F_NM710_ISHIDA              |
| 280 | (Object) Present 1                                    | F_NM720_ISHIDA              |
| 281 | (Object) Present 2                                    | F_NM730_ISHIDA              |
| 282 | (Object) Present 3                                    | F_NM740_ISHIDA              |
| 283 | (Object) Spikes (Outline) (Oogie Boogie)              | F_NM690_ISHIDA              |
| 284 | (Boss) Chandelier (Shadow Stalker & Dark Thorn)       | F_BB050                     |
| 285 | (Boss) Pillars (Shadow Stalker)                       | F_BB060                     |
| 286 | (Enemy) Ground (Shadow Stalker)                       | F_BB080                     |
| 287 | (NPC) Pooh                                            | H_PO010                     |
| 28A | (Player) Sora (Pride Lands)                           | P_LK100                     |
| 28B | (Object) Underworld Boat                              | F_HE570                     |
| 28D | (NPC) Dress                                           | F_NM570_ISHIDA              |
| 28E | (NPC) Maleficent                                      | N_EX790                     |
| 28F | (NPC) Olette                                          | H_EX760                     |
| 290 | (NPC) Maleficent                                      | H_EX620                     |
| 295 | (NPC) Simba                                           | N_LK040_OKA                 |
| 296 | (NPC) Hyena                                           | N_LK060_OKA                 |
| 297 | (NPC) Wildebeest                                      | N_LK070_OKA                 |
| 298 | (NPC) Kiara (Simba's Daughter)                        | N_LK080_OKA                 |
| 299 | (Boss) Shenzi                                         | B_LK100_00                  |
| 29A | (Boss) Banzai                                         | B_LK100_10                  |
| 29B | (Boss) Ed                                             | B_LK100_20                  |
| 29C | (Boss) Scar                                           | B_LK110                     |
| 29D | (Party) Goofy (Halloween Town)                        | P_EX030_NM                  |
| 29E | (Party) Donald (Halloween Town)                       | P_EX020_NM                  |
| 2A2 | (Object) Death Pool Door                              | F_HE550                     |
| 2A4 | (Object) Lantern                                      | F_BB100                     |
| 2A8 | (NPC) Ariel (White Dress)                             | N_LM070_MATSU               |
| 2A9 | (NPC) Ariel (Wedding Outfit)                          | N_LM080_MATSU               |
| 2AA | (NPC) Eric                                            | N_LM100_MATSU               |
| 2AB | (NPC) Eric (Weddding Outfit)                          | N_LM110_MATSU               |
| 2AC | (NPC) Red Fish                                        | N_LM210_MATSU               |
| 2AD | (NPC) Colorful Fish                                   | N_LM220_MATSU               |
| 2AE | (NPC) Dolphin                                         | N_LM230_MATSU               |
| 2AF | (NPC) Ariel (Blue Dress)                              | N_LM240_MATSU               |
| 2B0 | (NPC) Jetsam                                          | N_LM250_MATSU               |
| 2B1 | (NPC) Flotsam                                         | N_LM251_MATSU               |
| 2B2 | (Object) Jack's Santa Costume                         | F_NM630_ISHIDA              |
| 2B3 | (Object) Palace Gate                                  | F_MU570                     |
| 2B4 | (NPC) Jack's Sleigh                                   | N_NM120_ISHIDA              |
| 2B5 | (Player) Sora (Halloween Town)                        | P_EX100_NM                  |
| 2B7 | (Object) Crank                                        | F_BB110                     |
| 2B8 | (Object) Damaged Coliseum Wall                        | F_HE050                     |
| 2BA | (NPC) Namine                                          | H_EX600                     |
| 2BB | (Weapon) Kingdom Key (Halloween Town)                 | W_EX010_NM                  |
| 2BC | (Weapon) Oathkeeper (Halloween Town)                  | W_EX010_10_NM               |
| 2BD | (Weapon) Oblivion (Halloween Town)                    | W_EX010_20_NM               |
| 2BE | (Weapon) Mage's Staff (Halloween Town)                | W_EX020_NM                  |
| 2BF | (Weapon) Knight's Shield (Halloween Town)             | W_EX030_NM                  |
| 2C0 | (NPC Weapon) Battlefields of War                      | AURON_WEAPON                |
| 2C1 | (NPC) Selphie (School Uniform)                        | N_DI500                     |
| 2C2 | (NPC) Kairi's Handbag                                 | F_DI990                     |
| 2C3 | (NPC) Roxas                                           | H_EX510                     |
| 2C7 | (NPC) Kairi (School Uniform)                          | H_EX550                     |
| 2C8 | (NPC) Oogie Boogie                                    | H_NM010                     |
| 2C9 | (Object) Windows (Shadow Stalker) (Insivible)         | F_BB090                     |
| 2CA | (Partner) Lilliput Town 1                             | F_WI320                     |
| 2CB | (Partner) Lilliput Town 2                             | F_WI330                     |
| 2CC | (Partner) Lilliput Town 3                             | F_WI340                     |
| 2CD | (Partner) Lilliput Town 4                             | F_WI350                     |
| 2CE | (Boss) Beast                                          | P_BB000_BTL                 |
| 2CF | (NPC) Hayner                                          | H_EX740                     |
| 2D0 | (NPC) Pence                                           | H_EX750                     |
| 2D1 | (Enemy) Storm Rider's Barriers                        | B_MU130                     |
| 2D2 | (RTN) Chair                                           | F_BB600                     |
| 2D3 | (NPC) Chandelier Candles                              | F_BB690                     |
| 2D4 | (Party) Tron                                          | P_TR000                     |
| 2D6 | (Game Object) Destructable Box                        | F_BB120                     |
| 2D7 | (Enemy) Pete's Steamboat with Cornerstone             | F_WI380                     |
| 2D8 | (Enemy) Pete's Steamboat's Crane                      | F_WI390                     |
| 2D9 | (Object) Cardbox                                      | F_WI400                     |
| 2DA | (Object) Barrel                                       | F_WI410                     |
| 2DB | (Object) Dish                                         | F_WI420                     |
| 2DD | (Partner) Palace Gate (Invisible)                     | F_MU030                     |
| 2DE | (Object) Spinning Toy Box 1                           | F_WI070                     |
| 2DF | (Object) Spinning Toy Box 2                           | F_WI080                     |
| 2E0 | (Object) Spinning Couch                               | F_WI090                     |
| 2E1 | (Object) Spinning Chair 1                             | F_WI100                     |
| 2E2 | (Object) Spinning Chair 2                             | F_WI110                     |
| 2E3 | (Object) Piano (Invisible)                            | F_WI120                     |
| 2E4 | (Object) Spinning Shelf 1                             | F_WI130                     |
| 2E5 | (Object) Spinning Bookshelf                           | F_WI140                     |
| 2E6 | (Object) Spinning Shelf 2                             | F_WI150                     |
| 2E7 | (Object) Mickey's House Chandelier (Invisible)        | F_WI160                     |
| 2E8 | (Object) Fireplace (Invisible)                        | F_WI170                     |
| 2E9 | (Object) Chimney (Invisible)                          | F_WI180                     |
| 2EA | (Object) Spinning Toy Train                           | F_WI190                     |
| 2EB | (Object) Spinning Stool                               | F_WI200                     |
| 2EC | (Object) Spinning Dog Bed                             | F_WI210                     |
| 2ED | (Object) Sofa (Invisible)                             | F_WI220                     |
| 2EE | (Object) Wall Deer (Invisible)                        | F_WI230                     |
| 2EF | (Object) Wall Lamp (Invisible)                        | F_WI240                     |
| 2F0 | (Object) Christmas Tree (Invisible)                   | F_WI250                     |
| 2F1 | (Object) Drawer (Invisible)                           | F_WI260                     |
| 2F2 | (Object) Big Bookshelf (Invisible)                    | F_WI270                     |
| 2F3 | (Object) Big Cupboard (Invisible)                     | F_WI280                     |
| 2F4 | (Object) Painting (Invisible)                         | F_WI290                     |
| 2F5 | (Object) Wall Shelf (Invisible)                       | F_WI300                     |
| 2F6 | (Object) Black Hole                                   | F_WI310                     |
| 2F7 | (Object) Construction Platform                        | F_WI360                     |
| 2F9 | (Object) Agrabah Marketstall (Invisible)              | F_AL050                     |
| 2FA | (Object) Data Box (Object)                            | F_TR020                     |
| 2FB | (Object) Data Wall (Object)                           | F_TR030                     |
| 2FC | (Object) Grandstander Ball                            | F_TT020                     |
| 2FD | (Object) Cargo Climb Wagon                            | F_TT030                     |
| 2FE | (Game Object) Junk 1                                  | F_TT040                     |
| 300 | (Object) Warp Circle                                  | F_AL030                     |
| 301 | (Object) "Leave Book" (Reaction Command)              | F_PO000                     |
| 302 | (Object) "Open The Door" (Reaction Command)           | F_DC000                     |
| 303 | (Object) "Depart" (Reaction Command)                  | F_TR070                     |
| 304 | (Object) "Enter The Book" (Reaction Command)          | F_HB000                     |
| 309 | (NPC) Beast (Depressed)                               | P_BB000_TSURU               |
| 30A | (Summon) Stitch (Summon)                              | N_HB040_BTL                 |
| 30D | (NPC) Ballroom Door                                   | F_BB620                     |
| 30E | (Object) Steamboat's Top                              | F_WI530                     |
| 30F | (NPC) Tron                                            | P_TR000_TSURU               |
| 314 | (Weapon) Bone Fist (Invisible)                        | W_NM000                     |
| 315 | (Weapon) Energy Disk (Invisible)                      | W_TR000                     |
| 316 | (Weapon) Proud Fang (Invisible)                       | W_LK000                     |
| 317 | (Weapon) Way to Dawn                                  | W_EH000                     |
| 318 | (Player) Mickey                                       | P_EX220                     |
| 319 | (Pause Dummy) Party Member 1                          | MENU_FRIEND_1               |
| 31A | (Pause Dummy) Party Member 2                          | MENU_FRIEND_2               |
| 31B | (Boss) Demyx I                                        | B_EX120                     |
| 31C | (NPC) Beast (Ball Outfit)                             | H_BB020_TSURU               |
| 31D | (NPC) Belle (Ball Outfit)                             | H_BB040_TSURU               |
| 31E | (NPC) Simba                                           | H_LK020                     |
| 31F | (Object) Pillar (Dark Thorn)                          | F_BB130                     |
| 320 | (Enemy Object) Small Urn                              | F_HE030_S                   |
| 321 | (Enemy Object) Large Urn                              | F_HE030_L                   |
| 323 | (Player) Roxas (Valor Form) (Dual-Wield Roxas)        | P_EX110_BTLF                |
| 324 | (NPC) Nala                                            | H_LK030                     |
| 325 | (Object) Spitting Fountain                            | F_NM020                     |
| 326 | (Object) Guillotine                                   | F_NM000                     |
| 327 | (Object) Exploding Sewer (Invisible)                  | F_NM010                     |
| 328 | (Object) Spooky Door                                  | F_NM030                     |
| 329 | (Object) The Experiment's Leg                         | F_NM560_ISHIDA              |
| 32A | (Object) Christmas Town Door                          | F_NM620_ISHIDA              |
| 32B | (Object) Decoy Present                                | F_NM650_ISHIDA              |
| 32C | (Object) Conveyor Belt                                | F_NM680_ISHIDA              |
| 32D | (Object) Rope                                         | F_NM750_ISHIDA              |
| 32E | (Object) Sally's Leg                                  | F_NM760_ISHIDA              |
| 331 | (RTN) Belle                                           | N_BB010_RTN                 |
| 332 | (Treasure) Small Chest (Agrabah)                      | F_EX030_AL                  |
| 333 | (Treasure) Small Chest (Port Royal)                   | F_EX030_CA                  |
| 334 | (Treasure) Small Chest (Halloween Town)               | F_EX030_NM                  |
| 335 | (Treasure) Small Chest (Land of Dragons)              | F_EX030_MU                  |
| 336 | (Treasure) Small Chest (100 Acre Woods)               | F_EX030_PO                  |
| 337 | (Treasure) Small Chest (Disney Castle)                | F_EX030_DC                  |
| 338 | (Treasure) Small Chest (Timeless River)               | F_EX030_WI                  |
| 339 | (Treasure) Small Chest (The World That Never Was)     | F_EX030_EH                  |
| 33A | (Treasure) Large Chest (Beast's Castle)               | F_EX040_BB                  |
| 33B | (Treasure) Large Chest (Olympus Coliseum)             | F_EX040_HE                  |
| 33C | (Treasure) Large Chest (Agrabah)                      | F_EX040_AL                  |
| 33D | (Treasure) Large Chest (Port Royal)                   | F_EX040_CA                  |
| 33E | (Treasure) Large Chest (Halloween Town)               | F_EX040_NM                  |
| 33F | (Treasure) Large Chest (Land of Dragons)              | F_EX040_MU                  |
| 340 | (Treasure) Large Chest (100 Acre Woods)               | F_EX040_PO                  |
| 341 | (Treasure) Large Chest (Disney Castle)                | F_EX040_DC                  |
| 342 | (Treasure) Large Chest (Timeless River)               | F_EX040_WI                  |
| 343 | (Treasure) Large Chest (The World That Never Was)     | F_EX040_EH                  |
| 344 | (NPC) Demyx                                           | H_EX580                     |
| 345 | (Object) Toy Duck                                     | F_NM510_ISHIDA              |
| 346 | (Object) Jack-in-the-Box                              | F_NM520_ISHIDA              |
| 347 | (Object) Dr. Finklestein's Lab Door                   | F_NM530_ISHIDA              |
| 351 | (Object) ???                                          | F_HB010                     |
| 353 | (Partner) Burning House                               | F_WI020                     |
| 357 | (NPC) Tron                                            | H_TR010                     |
| 358 | (Object) ???                                          | F_AL570_MATSU               |
| 35B | (Player) Sora (A Blustery Rescue)                     | PO06_PLAYER                 |
| 35C | (Player) Sora (Hunny Slider)                          | PO07_PLAYER                 |
| 35D | (Player) Sora (Balloon Bounce)                        | PO08_PLAYER                 |
| 35E | (Boss) Sark                                           | N_TR010_BTL                 |
| 35F | (Boss) MCP's Walls                                    | F_TR050                     |
| 360 | (Object) Sark's Wall                                  | F_TR060                     |
| 361 | (Large Boss) Pyramid                                  | B_EX200                     |
| 362 | (NPC) Elizabeth                                       | H_CA020                     |
| 384 | (Weapon) Antiform Dummy                               | W_EX000                     |
| 385 | (NPC) Sark                                            | N_TR010_TSURU               |
| 386 | (Player) Sora (No Keyblade)                           | LAST_ATTACKER               |
| 387 | (NPC) Ursula (Giant)                                  | N_LM270_MATSU               |
| 388 | (NPC) Ursula's Tentacles (Underground)                | N_LM280_MATSU               |
| 389 | (NPC) Donald (Atlantica)                              | H_LM070                     |
| 38A | (NPC) Ursula                                          | H_LM090                     |
| 38C | (NPC) Ursula                                          | N_LM290_MATSU               |
| 38F | (Object) Eric's Boat                                  | F_LM570_MATSU               |
| 390 | (Object) Ship Debris                                  | F_LM580_MATSU               |
| 391 | (Object) Wooden Plank                                 | F_LM590_MATSU               |
| 394 | (NPC) Jack Sparrow (Undead) (Attackable)              | P_CA000_SKL_NPC             |
| 395 | (NPC) Merlin                                          | N_HB030_TSURU               |
| 396 | (Party) Donald (Atlantica)                            | N_LM010_PLY                 |
| 397 | (Party) Goofy (Atlantica)                             | N_LM020_PLY                 |
| 39A | (Large Boss) Hydra's Head                             | B_HE110                     |
| 39C | (Object) Space Paranoids Elevator                     | F_TR510                     |
| 39D | (Object) Space Paranoids Terminal                     | F_TR520                     |
| 39E | (Object) Solar Sailer                                 | F_TR540                     |
| 39F | (NPC) Tron                                            | H_TR010_TSURU               |
| 3A0 | (NPC) Conveyor Belt (Oogie Boogie) (Invisible)        | F_NM140                     |
| 3A1 | (World Map) Gummi Ship                                | WM_CURSOR                   |
| 3A2 | (World Map) Twilight Town                             | WM_SYMBOL_TT                |
| 3A3 | (World Map) Hollow Bastion                            | WM_SYMBOL_HB                |
| 3A4 | (World Map) Land of Dragons                           | WM_SYMBOL_MU                |
| 3A5 | (World Map) Beast's Castle                            | WM_SYMBOL_BB                |
| 3A6 | (World Map) Olympus Coliseum                          | WM_SYMBOL_HE                |
| 3A7 | (World Map) Disney Castle                             | WM_SYMBOL_DC                |
| 3A8 | (World Map) Atlantica                                 | WM_SYMBOL_LM                |
| 3A9 | (World Map) Port Royal                                | WM_SYMBOL_CA                |
| 3AA | (World Map) Halloween Town                            | WM_SYMBOL_NM                |
| 3AB | (World Map) Agrabah                                   | WM_SYMBOL_AL                |
| 3AC | (World Map) Pride Lands                               | WM_SYMBOL_LK                |
| 3AE | (World Map) Gummi Ship                                | WM_GUMI_01                  |
| 3B6 | (Object) Mickey's Throne                              | F_DC510                     |
| 3B8 | (Prizebox) Item Drop                                  | PRIZE_BOX_YELLOW            |
| 3B9 | (Prizebox) Synthesis Item Drop                        | PRIZE_BOX_RED               |
| 3BA | (Prizebox) Special Item Drop                          | PRIZE_BOX_BLUE              |
| 3BB | (Prizebox) Special Synthesis Item Drop                | PRIZE_BOX_GREEN             |
| 3BC | (Object) Box (Oogie Boogie)                           | F_NM100                     |
| 3BD | (Enemy Object) Oogie's Gift (contains Enemy)          | F_NM110                     |
| 3BE | (Player) Sora (Atlantica)                             | P_LM100                     |
| 3C4 | (Large Boss) Sark (Giant)                             | N_TR010_BTL_L               |
| 3C6 | (Object) Spikes (Oogie Boogie)                        | F_NM120                     |
| 3C7 | (Object) Present Generator                            | F_NM160                     |
| 3C8 | (Player) Present Gun                                  | F_NM180                     |
| 3C9 | (Object) Conveyor Warp (Oogie Boogie)                 | F_NM130                     |
| 3DA | (NPC) Organization XIII (Hooded)                      | N_EX770                     |
| 3DB | (Game Object) Past Pete (Ally)                        | N_WI010_BTL                 |
|     | <ul><li>00 - Hostile without RC                       |                             |
|     | <ul><li>01 - Hostile with RC                          |                             |
|     | <ul><li>02 - Friendly                                 |                             |
| 3DC | (Object) Auron Statue                                 | F_HE600                     |
| 3DE | (NPC) Diablo (Maleficent's Raven)                     | N_EX800                     |
| 3E0 | (Enemy) Lock (Prison Keeper)                          | N_NM050_BTL_2               |
| 3E1 | (Enemy) Shock (Prison Keeper)                         | N_NM060_BTL_2               |
| 3E2 | (Enemy) Barrel (Prison Keeper)                        | N_NM070_BTL_2               |
| 3E3 | (NPC) Shan-Yu                                         | H_MU050                     |
| 3E4 | (RTN) Lumiere                                         | N_BB060_RTN                 |
| 3E5 | (Boss) Xaldin                                         | B_EX130                     |
| 3E6 | (Player) Sora (Valor Form) (Halloween Town)           | P_EX100_NM_BTLF             |
| 3E7 | (Player) Sora (Wisdom Form) (Halloween Town)          | P_EX100_NM_MAGF             |
| 3E8 | (Player) Sora (Master Form) (Halloween Town)          | P_EX100_NM_TRIF             |
| 3E9 | (Player) Sora (Final Form) (Halloween Town)           | P_EX100_NM_ULTF             |
| 3EA | (Player) Sora (Anti Form) (Halloween Town)            | P_EX100_NM_HTLF             |
| 3EB | (Enemy) Oogie's Platform (Oogie Boogie)               | F_NM080                     |
| 3EC | (Object) Timeless River Door                          | F_DC580                     |
| 3ED | (NPC) Organization XIII (Hooded)                      | N_EX850                     |
| 3EE | (Pause Dummy) Party Member 3                          | MENU_FRIEND_3               |
| 3EF | (Object) Audience Chamber Door                        | F_DC520                     |
| 3F0 | (NPC) Jack Skellington                                | H_NM000                     |
| 3F1 | (NPC) Xaldin (with Spears)                            | H_EX670                     |
| 3F3 | (NPC) Secret Passage Wall                             | F_BB680                     |
| 3F4 | (NPC) Barbossa (Attackable)                           | B_CA010_HUM_NPC             |
| 3F5 | (NPC) Barbossa (Undead) (Attackable)                  | B_CA010_SKL_NPC             |
| 3F7 | (Boss) Barbossa                                       | B_CA010                     |
| 3F8 | (Game Object) ???                                     | F_TR080                     |
| 3F9 | (Game Object) ???                                     | F_TR090                     |
| 3FA | (Game Object) ???                                     | F_TR100                     |
| 3FB | (Game Object) ???                                     | F_TR110                     |
| 3FC | (Game Object) ???                                     | F_TR120                     |
| 3FD | (Game Object) ???                                     | F_TR130                     |
| 3FE | (Object) Pyramid                                      | F_MU590                     |
| 3FF | (RTN) Beast (Ball Outfit)                             | N_BB020_RTN                 |
| 400 | (RTN) Chip                                            | N_BB040_RTN                 |
| 401 | (RTN) Cogsworth                                       | N_BB050_RTN                 |
| 402 | (RTN) Mrs. Potts                                      | N_BB070_RTN                 |
| 403 | (RTN) Wardrobe                                        | N_BB080_RTN                 |
| 404 | (RTN) Belle (Ball Outfit)                             | N_BB090_RTN                 |
| 405 | (RTN) Beast                                           | P_BB000_RTN                 |
| 406 | (Minigame) ???                                        | TR_PLAYER                   |
| 409 | (Game Object) Port Royal Crane                        | F_CA030_DARK                |
| 40A | (Game Object) Port Royal Crane                        | F_CA030_LIGHT               |
| 40B | (Boss) Volcanic Lord                                  | B_AL100_FIRE                |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - Hades Paradox Cup                        |                             |
| 40C | (Boss) Blizzard Lord                                  | B_AL100_ICE                 |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><li>01 - Hades Paradox Cup                        |                             |
| 40D | (RTN) Jack Sparrow                                    | P_CA000_RTN                 |
| 40E | (RTN) Elizabeth                                       | N_CA010_RTN                 |
| 40F | (RTN) Will Turner                                     | N_CA020_RTN                 |
| 411 | (Object) Coliseum Debris                              | F_HE560                     |
| 412 | (Object) Marketstall                                  | F_AL520_MATSU               |
| 413 | (NPC) Jack Sparrow (Undead)                           | H_CA030                     |
| 415 | (NPC) Past Mickey                                     | N_WI050_ISHI                |
| 418 | (NPC) Triton (Algae)                                  | N_LM300_MATSU               |
| 422 | (RTN) Iago                                            | N_AL020_RTN                 |
| 423 | (Game Object) Present Box (Battle)                    | F_NM170_CATCH               |
| 424 | (Enemy) Present Box XL                                | F_NM170_XL                  |
| 425 | (Enemy) Present Box L                                 | F_NM170_L                   |
| 426 | (Enemy) Present Box M                                 | F_NM170_M                   |
| 427 | (Enemy) Present Box S                                 | F_NM170_S                   |
| 428 | (RTN) Pooh                                            | N_PO010_RTN                 |
| 429 | (RTN) Tigger                                          | N_PO020_RTN                 |
| 42A | (RTN) Piglet                                          | N_PO030_RTN                 |
| 42B | (RTN) Rabbit                                          | N_PO050_RTN                 |
| 42C | (RTN) Owl                                             | N_PO060_RTN                 |
| 42D | (RTN) Kanga                                           | N_PO080_RTN                 |
| 42E | (Object) Burnt Branch                                 | F_MU530                     |
| 42F | (NPC) Barbossa                                        | H_CA050                     |
| 430 | (Object) Mysterious Tower Train                       | F_TT600                     |
| 431 | (Object) Mysterious Tower Train Door                  | F_TT610                     |
| 432 | (Object) Train Gate 0                                 | F_TT790                     |
| 433 | (RTN) Donald                                          | P_EX020_RTN                 |
| 434 | (RTN) Goofy                                           | P_EX030_RTN                 |
| 435 | (RTN) Ariel                                           | N_LM030_RTN                 |
| 436 | (RTN) Sebastian                                       | N_LM050_RTN                 |
| 437 | (RTN) Flounder                                        | N_LM060_RTN                 |
| 43E | (NPC) Will Turner                                     | H_CA040                     |
| 43F | (RTN) Shang                                           | N_MU010_RTN                 |
| 440 | (RTN) Yao                                             | N_MU020_RTN                 |
| 441 | (RTN) Chien-Po                                        | N_MU030_RTN                 |
| 442 | (RTN) Ling                                            | N_MU040_RTN                 |
| 443 | (RTN) Emperor of China                                | N_MU050_RTN                 |
| 444 | (RTN) Chinese Soldier (Sword)                         | N_MU060_RTN                 |
| 445 | (RTN) Chinese Soldier (Spear)                         | N_MU070_RTN                 |
| 446 | (RTN) Hercules                                        | N_HE010_RTN                 |
| 44D | (RTN) Phil                                            | N_HE020_RTN                 |
| 44E | (RTN) Megara                                          | N_HE030_RTN                 |
| 44F | (RTN) Pegasus                                         | N_HE040_RTN                 |
| 450 | (RTN) Pain                                            | N_HE050_RTN                 |
| 451 | (RTN) Panic                                           | N_HE060_RTN                 |
| 452 | (RTN) Hades                                           | B_HE030_RTN                 |
| 453 | (Enemy) Pirate A (Axe)                                | B_CA020                     |
| 454 | (Enemy) Pirate B (Bomb)                               | B_CA030                     |
| 455 | (Enemy) Pirate C (Gun)                                | B_CA040                     |
| 456 | (World Map) The World that Never Was                  | WM_SYMBOL_EH                |
| 457 | (Game Object) Whirlwind                               | F_MU070_BOSS                |
| 459 | (Boss) Groundshaker                                   | B_LK120                     |
| 45A | (Enemy) Strafer                                       | M_EX610                     |
| 45B | (Summon) Peter Pan                                    | P_EX330                     |
| 471 | (Object) Cursed Medallion                             | F_CA670                     |
| 472 | (Object) Cursed Medallion (Bloody)                    | F_CA671                     |
| 473 | (Object) Opened Present                               | F_NM540_ISHIDA              |
| 487 | (Shop) Moogle                                         | SHOP_POINT_SUB              |
| 488 | (RTN) Peddler                                         | N_AL080_RTN                 |
| 48A | (RTN) Past Pete                                       | N_WI010_RTN                 |
| 48B | (RTN) Pete                                            | N_EX760_RTN                 |
| 48C | (RTN) Horace Horsecollar                              | N_WI020_RTN                 |
| 48D | (RTN) Clarabelle Cow                                  | N_WI030_RTN                 |
| 48E | (RTN) Clara Cluck                                     | N_WI040_RTN                 |
| 48F | (RTN) Minnie                                          | N_DC010_RTN                 |
| 490 | (RTN) Daisy                                           | N_DC020_RTN                 |
| 491 | (RTN) Chip                                            | N_DC030_RTN                 |
| 492 | (RTN) Dale                                            | N_DC040_RTN                 |
| 493 | (RTN) Broomstick                                      | N_DC050_RTN                 |
| 494 | (RTN) Merlin                                          | N_HB030_RTN                 |
| 496 | (RTN) Sally                                           | N_NM010_RTN                 |
| 497 | (RTN) Dr. Finklestein                                 | N_NM020_RTN                 |
| 498 | (RTN) Mayor                                           | N_NM040_RTN                 |
| 499 | (RTN) Lock                                            | N_NM050_RTN                 |
| 49A | (RTN) Shock                                           | N_NM060_RTN                 |
| 49B | (RTN) Barrel                                          | N_NM070_RTN                 |
| 49C | (RTN) Santa Claus                                     | N_NM090_RTN                 |
| 49D | (RTN) Green Elf                                       | N_NM100_RTN                 |
| 49E | (RTN) Red Elf                                         | N_NM110_RTN                 |
| 49F | (NPC) King Triton                                     | H_LM040                     |
| 4A0 | (Enemy) Demyx's Water Clone                           | M_EX880_DANCER              |
| 4A1 | (Shop) Moogle Shop (Dummy)                            | SHOP_POINT                  |
| 4A2 | (RTN) Aladdin                                         | P_AL000_RTN                 |
| 4A3 | (RTN) Abu                                             | N_AL030_RTN                 |
| 4A4 | (RTN) Jasmine                                         | N_AL040_RTN                 |
| 4A7 | (Object) "Barbossa's Sword"                           | F_CA730                     |
| 4A8 | (Object) Cursed Medallion                             | F_CA740                     |
| 4A9 | (Object) Cursed Medallion (Bloody)                    | F_CA741                     |
| 4AB | (RTN) Timon                                           | N_LK010_RTN                 |
| 4AC | (RTN) Pumbaa                                          | N_LK020_RTN                 |
| 4AD | (RTN) Nala                                            | N_LK030_RTN                 |
| 4AE | (RTN) Lioness                                         | N_LK050_RTN                 |
| 4AF | (RTN) Rafiki                                          | N_LK120_RTN                 |
| 4B0 | (RTN) Simba                                           | P_LK000_RTN                 |
| 4B3 | (RTN) Ping                                            | P_MU010_RTN                 |
| 4B4 | (Player) Sora (No Keyblade)                           | LAST_HITMARK                |
| 4B5 | (RTN) Auron                                           | P_HE000_RTN                 |
| 4B6 | (NPC) Organization XIII (Hooded)                      | N_EX820                     |
| 4B8 | (Boss) Hostile Program                                | B_TR000                     |
| 4B9 | (Object) Necklace                                     | F_LM530_MATSU               |
| 4BA | (NPC) Eric                                            | H_LM060                     |
| 4BB | (Partner) Minnie                                      | N_DC010_BTL                 |
| 4BC | (RTN) Eeyore                                          | N_PO040_RTN                 |
| 4BD | (RTN) Roo                                             | N_PO070_RTN                 |
| 4BE | (RTN) Gopher                                          | N_PO090_RTN                 |
| 4BF | (RTN) Kanga & Roo                                     | N_PO100_RTN                 |
| 4C2 | (NPC) Ariel                                           | H_LM030                     |
| 4C3 | (NPC) Ariel (White Dress)                             | H_LM050                     |
| 4C4 | (Enemy) Shadow (Halloween Town)                       | M_EX020_NM                  |
| 4C5 | (Object) ???                                          | F_CA020                     |
| 4C6 | (Game Object) Burning Barrel                          | F_CA050                     |
| 4CB | (RTN) Donald (Altantica)                              | N_LM010_RTN                 |
| 4CC | (RTN) Goofy (Atlantica)                               | N_LM020_RTN                 |
| 4CD | (RTN) Triton                                          | N_LM040_RTN                 |
| 4CE | (NPC) Roxas (Coat)                                    | H_EX650                     |
| 4D0 | (Party) Jack Sparrow (Unused?)                        | P_CA000_HUMAN               |
| 4D1 | (Object) Interceptor                                  | F_CA550                     |
| 4D2 | (Object) Black Pearl (Intact Sails)                   | F_CA650                     |
| 4D3 | (Object) Black Pearl (Blurry)                         | F_CA660                     |
| 4D4 | (Object) Black Pearl                                  | F_CA720                     |
| 4D5 | (Object) Courtyard Door                               | F_DC530                     |
| 4D6 | (Object) Mickey's House Door                          | F_WI510                     |
| 4D7 | (Enemy) Hayner                                        | N_EX500_BTL                 |
| 4D8 | (Object) Pete's Timeless River Door                   | F_WI550                     |
| 4D9 | (Object) Timeless River Door                          | F_WI500                     |
| 4DA | (Object) Skill and Crossbones                         | W_CA000_HUMAN               |
| 4DB | (Object) Ursula's Contract                            | F_LM600_MATSU               |
| 4DC | (Partner) Axel                                        | B_EX110_FRIEND              |
| 4DD | (Object) Trident                                      | F_LM610_MATSU               |
| 4DE | (Object) Harpoon                                      | F_LM700_MATSU               |
| 4DF | (Minigame) ???                                        | PO06_F_ZZ000                |
| 4E0 | (NPC) Pirate A (Attackable)                           | B_CA020_HUM_OKA             |
| 4E6 | (NPC) Pirate A (Undead) (Attackable)                  | B_CA020_SKL_OKA             |
| 4E7 | (NPC) Pirate B (Attackable)                           | B_CA030_HUM_OKA             |
| 4E8 | (NPC) Pirate B (Undead) (Attackable)                  | B_CA030_SKL_OKA             |
| 4E9 | (NPC) Pirate C (Attackable)                           | B_CA040_HUM_OKA             |
| 4EA | (NPC) Pirate C (Undead) (Attackable)                  | B_CA040_SKL_OKA             |
| 4EB | (Object) Scroll                                       | F_LM510_MATSU               |
| 4EC | (Object) Music Sheet                                  | F_LM520_MATSU               |
| 4ED | (RTN) Tron                                            | P_TR000_RTN                 |
| 4EE | (NPC) Pluto                                           | N_DC060_OKA                 |
| 4EF | (NPC) Jiminy                                          | N_DC070_OKA                 |
| 4F0 | (NPC) Vanessa (Ursula's Disguise)                     | N_LM260_MATSU               |
| 4F1 | (NPC) Huey                                            | N_HB020_TSURU               |
| 4F2 | (Object) Ansem's Study Door                           | F_HB630                     |
| 4F3 | (Object) Thank You! (Tron's Message)                  | F_HB660                     |
| 4F4 | (Summon) Tinker Bell                                  | P_EX340                     |
| 4F5 | (Party) Goofy (Timeless River)                        | P_WI030                     |
| 4FB | (RTN) Organization XIII (Hooded)                      | N_EX780_RTN                 |
| 4FC | (Object) Fish Skeleton                                | F_LM710_MATSU               |
| 4FD | (NPC) Young Simba                                     | N_LK090_MATSU               |
| 4FE | (Object) Shell                                        | F_LM560_MATSU               |
| 4FF | (Player) Sora (On Carpet)                             | P_EX100_AL_CARPET           |
| 500 | (RTN) Scrooge                                         | N_HB010_RTN                 |
| 501 | (RTN) Huey                                            | N_HB020_HUEY_RTN            |
| 502 | (RTN) Dewey                                           | N_HB020_DEWEY_RTN           |
| 503 | (RTN) Louie                                           | N_HB020_LOUIE_RTN           |
| 504 | (RTN) Leon                                            | N_HB530_RTN                 |
| 505 | (RTN) Cid                                             | N_HB540_RTN                 |
| 506 | (RTN) Cloud                                           | N_HB550_RTN                 |
| 507 | (RTN) Aerith                                          | N_HB560_RTN                 |
| 508 | (RTN) Tifa                                            | N_HB570_RTN                 |
| 509 | (RTN) Yuffie                                          | N_HB580_RTN                 |
| 50A | (RTN) Sephiroth                                       | N_HB590_RTN                 |
| 50B | (RTN) Yuna                                            | N_HB600_RTN                 |
| 50C | (RTN) Rikku                                           | N_HB610_RTN                 |
| 50D | (RTN) Paine                                           | N_HB620_RTN                 |
| 50E | (RTN) Mickey (Coat)                                   | P_EX210_RTN                 |
| 50F | (RTN) Moogle                                          | N_EX640_MOOGLE_RTN          |
| 510 | (RTN) Hollow Bastion Boy 1                            | N_EX650_HB_BOY_A_RTN        |
| 512 | (RTN) Hollow Bastion Lady 1                           | N_EX660_HB_LADY_A_RTN       |
| 513 | (RTN) Hollow Bastion Girl 1                           | N_EX670_HB_GIRL_A_RTN       |
| 514 | (RTN) Hollow Bastion Man 1                            | N_EX680_HB_MAN_A_RTN        |
| 515 | (RTN) Hollow Bastion Man 2                            | N_EX680_HB_MAN_B_RTN        |
| 516 | (RTN) Hollow Bastion Item Shop Guy                    | N_EX680_HB_ITEM_RTN         |
| 517 | (RTN) Hollow Bastion Woman 1                          | N_EX690_HB_WOMAN_A_RTN      |
| 518 | (RTN) Hollow Bastion Woman 2                          | N_EX690_HB_WOMAN_B_RTN      |
| 51A | (RTN) Hollow Bastion Weapon Shop Guy                  | N_EX700_HB_WEAPON_RTN       |
| 51D | (RTN) Hayner                                          | N_EX500_RTN                 |
| 51E | (RTN) Pence                                           | N_EX510_RTN                 |
| 51F | (RTN) Olette                                          | N_EX520_RTN                 |
| 520 | (RTN) Namine                                          | N_EX620_RTN                 |
| 521 | (RTN) Vivi                                            | N_EX610_RTN                 |
| 522 | (RTN) Seifer                                          | N_EX570_RTN                 |
| 523 | (RTN) Raijin                                          | N_EX580_RTN                 |
| 524 | (RTN) Fujin                                           | N_EX590_RTN                 |
| 525 | (RTN) Setzer                                          | N_EX600_RTN                 |
| 526 | (RTN) Yen Sid                                         | N_TT010_RTN                 |
| 527 | (RTN) Flora                                           | N_TT020_RTN                 |
| 528 | (RTN) Fauna                                           | N_TT030_RTN                 |
| 529 | (RTN) Merryweather                                    | N_TT040_RTN                 |
| 52A | (RTN) Twilight Town Boy 1                             | N_EX650_TT_BOY_A_RTN        |
| 52B | (RTN) Twilight Town Boy 2                             | N_EX650_TT_BOY_B_RTN        |
| 52D | (RTN) Twilight Town Girl 1                            | N_EX670_TT_GIRL_A_RTN       |
| 52E | (RTN) Twilight Town Girl 2                            | N_EX670_TT_GIRL_B_RTN       |
| 52F | (RTN) Twilight Town Man 1                             | N_EX680_TT_MAN_A_RTN        |
| 530 | (RTN) Twilight Town Man 2                             | N_EX680_TT_MAN_B_RTN        |
| 531 | (RTN) Twilight Town Item Shop Guy                     | N_EX680_TT_ITEM_RTN         |
| 532 | (RTN) Twilight Town Struggle Referee                  | N_EX680_TT_REFEREE_RTN      |
| 533 | (RTN) Twilight Town Woman 1                           | N_EX690_TT_WOMAN_A_RTN      |
| 534 | (RTN) Twilight Town Woman 2                           | N_EX690_TT_WOMAN_B_RTN      |
| 539 | (RTN) Twilight Town Weapon Shop Guy                   | N_EX700_TT_WEAPON_RTN       |
| 53A | (RTN) Twilight Town Lady 1                            | N_EX660_TT_LADY_A_RTN       |
| 53D | (RTN) Twilight Town Sweets Shop Lady                  | N_EX710_TT_SWEETS_RTN       |
| 541 | (RTN) Twilight Town Struggle MC                       | N_EX700_TT_SPONSOR_RTN      |
| 542 | (RTN) Hollow Bastion Boy 2                            | N_EX650_HB_PROTECT_RTN      |
| 543 | (RTN) Hollow Bastion Accessory Shop Lady              | N_EX690_HB_ACCE_RTN         |
| 544 | (RTN) Hollow Bastion Old Woman 1                      | N_EX710_HB_OLD_F_A_RTN      |
| 545 | (RTN) Hollow Bastion Old Man 1                        | N_EX810_HB_OLD_M_A_RTN      |
| 546 | (RTN) Twilight Town Boy 3                             | N_EX650_TT_PROTECT_RTN      |
| 547 | (RTN) Twilight Town Accessory Shop Lady               | N_EX690_TT_ACCE_RTN         |
| 548 | (RTN) Twilight Town Man with Moustache 1              | N_EX700_TT_GENTL_A_RTN      |
| 549 | (RTN) Twilight Town Man with Moustache 2              | N_EX700_TT_GENTL_B_RTN      |
| 54A | (RTN) Twilight Town Man Old Man 1                     | N_EX810_TT_OLD_M_A_RTN      |
| 54B | (RTN) Twilight Town Man Old Woman 1                   | N_EX710_TT_OLD_F_A_RTN      |
| 54C | (NPC) Shan Yu (Attackable)                            | B_MU100_HOOD                |
| 54D | (NPC) Shan Yu                                         | H_MU050_HOOD                |
| 54E | (RTN) Dog                                             | N_EX720_RTN                 |
| 54F | (RTN) Cat                                             | N_EX730_RTN                 |
| 550 | (RTN) Dove                                            | N_EX740_RTN                 |
| 551 | (Partner) Timon                                       | N_LK010_BTL                 |
| 552 | (Partner) Timon & Pumbaa                              | N_LK020_BTL                 |
| 553 | (NPC) Sora (Atlantica)                                | H_EX630                     |
| 554 | (Party) Goofy (Space Paranoids)                       | P_EX030_TR                  |
| 555 | (Enemy) Shadow Swarm                                  | M_EX020_RAW                 |
| 556 | (Crowd) 1000 Heartless                                | M_EX760_CROWD               |
| 557 | (Crowd) Summit Heartless                              | M_EX660_CROWD               |
| 558 | (Enemy) Rapid Thruster Swarm                          | M_EX660_RAW                 |
| 559 | (Object) Wall (Hostile Program)                       | F_TR560                     |
| 55A | (Party) Donald (Space Paranoids)                      | P_EX020_TR                  |
| 55B | (NPC) Goofy (Atlantica)                               | H_LM080                     |
| 55C | (NPC) Santa's Sleigh                                  | N_NM130_ISHIDA              |
| 55E | (Weapon) Adamant Shield                               | W_EX030_10                  |
| 55F | (Weapon) Adamant Shield (Halloween Town)              | W_EX030_10_NM               |
| 560 | (Weapon) Chain Gear                                   | W_EX030_20                  |
| 561 | (Weapon) Chain Gear (Halloween Town)                  | W_EX030_20_NM               |
| 562 | (Weapon) Ogre Shield                                  | W_EX030_30                  |
| 563 | (Weapon) Ogre Shield (Halloween Town)                 | W_EX030_30_NM               |
| 564 | (Weapon) Falling Star                                 | W_EX030_40                  |
| 565 | (Weapon) Falling Star (Halloween Town)                | W_EX030_40_NM               |
| 566 | (Weapon) Dreamcloud                                   | W_EX030_50                  |
| 567 | (Weapon) Dreamcloud (Halloween Town)                  | W_EX030_50_NM               |
| 568 | (Weapon) Knight Defender                              | W_EX030_60                  |
| 569 | (Weapon) Knight Defender (Halloween Town)             | W_EX030_60_NM               |
| 56A | (Weapon) Genji Shield                                 | W_EX030_70                  |
| 56B | (Weapon) Genji Shield (Halloween Town)                | W_EX030_70_NM               |
| 56C | (Weapon) Akashic Record                               | W_EX030_80                  |
| 56D | (Weapon) Akashic Record (Halloween Town)              | W_EX030_80_NM               |
| 56E | (Weapon) Nobody Guard                                 | W_EX030_90                  |
| 56F | (Weapon) Nobody Guard (Halloween Town)                | W_EX030_90_NM               |
| 570 | (Weapon) Detection Shield                             | W_EX030_Y0                  |
| 571 | (Game Object) Boulder 1 (Pete)                        | F_HE020_C1                  |
| 572 | (Game Object) Boulder 2 (Pete)                        | F_HE020_C2                  |
| 595 | (NPC) Donald (Space Paranoids)                        | H_ZZ020_TR                  |
| 596 | (Weapon) Hammer Staff                                 | W_EX020_10                  |
| 597 | (Weapon) Victory Bell                                 | W_EX020_20                  |
| 598 | (Weapon) Meteor Staff                                 | W_EX020_30                  |
| 599 | (Weapon) Comet Staff                                  | W_EX020_40                  |
| 59A | (Weapon) Lord's Broom                                 | W_EX020_50                  |
| 59B | (Weapon) Wisdom Wand                                  | W_EX020_60                  |
| 59C | (Weapon) Rising Dragon                                | W_EX020_70                  |
| 59D | (Weapon) Nobody Lance                                 | W_EX020_80                  |
| 59E | (Weapon) Shaman's Relic                               | W_EX020_90                  |
| 59F | (Weapon) Hammer Staff (Halloween Town)                | W_EX020_10_NM               |
| 5A0 | (Weapon) Victory Bell (Halloween Town)                | W_EX020_20_NM               |
| 5A1 | (Weapon) Meteor Staff (Halloween Town)                | W_EX020_30_NM               |
| 5A2 | (Weapon) Comet Staff (Halloween Town)                 | W_EX020_40_NM               |
| 5A3 | (Weapon) Lord's Broom (Halloween Town)                | W_EX020_50_NM               |
| 5A4 | (Weapon) Wisdom Wand (Halloween Town)                 | W_EX020_60_NM               |
| 5A5 | (Weapon) Rising Dragon (Halloween Town)               | W_EX020_70_NM               |
| 5A6 | (Weapon) Nobody Lance (Halloween Town)                | W_EX020_80_NM               |
| 5A7 | (Weapon) Shaman's Relic (Halloween Town)              | W_EX020_90_NM               |
| 5A8 | (Weapon) Detection Staff                              | W_EX020_Y0                  |
| 5A9 | (Object) Prince Eric Statue                           | F_LM540_MATSU               |
| 5AA | (Object) Prince Eric Statue's Face                    | F_LM550_MATSU               |
| 5AB | (Game Object) Skateboard (Simulated Twilight Town)    | F_TT010                     |
| 5AC | (Object) Treasure                                     | F_LM620_MATSU               |
| 5AD | (Object) Empty Jack-in-the-Box                        | F_LM630_MATSU               |
| 5AE | (Object) Jack-in-the-Box                              | F_LM640_MATSU               |
| 5AF | (Object) Candelabrum                                  | F_LM650_MATSU               |
| 5B0 | (Object) Fork                                         | F_LM670_MATSU               |
| 5B1 | (Object) Globe                                        | F_LM760_MATSU               |
| 5B2 | (Object) Blue Balloon                                 | F_PO630                     |
| 5B3 | (Object) Empty Honey Pot                              | F_PO680                     |
| 5B4 | (Object) Honey Pot                                    | F_PO690                     |
| 5B5 | (Object) Stool                                        | F_HB580                     |
| 5B6 | (Object) Giant Winnie the Pooh Book (Scratched Cover) | F_PO510                     |
| 5B7 | (Object) Eeyore's House                               | F_PO600                     |
| 5B8 | (Object) Carrot (Outline)                             | F_PO640                     |
| 5B9 | (Object) Pumpkin (Outline)                            | F_PO650                     |
| 5BA | (Object) Cabbage (Outline)                            | F_PO660                     |
| 5BB | (Object) Sunset Terrace Tram                          | F_TT000                     |
| 5BC | (Enemy) Armored Knight Swarm                          | M_EX760_RAW                 |
| 5BD | (Enemy) Surveillance Robot Swarm                      | M_EX770_RAW                 |
| 5BE | (Object) Explosive Boxes (Invisible)                  | F_CA060                     |
| 5BF | (Object) Snake Vase                                   | F_AL710_MATSU               |
| 5C0 | (Object) Purple Glazed Tile                           | F_AL720_MATSU               |
| 5C1 | (Object) Rock Formation                               | F_AL730_MATSU               |
| 5C2 | (NPC) Rock Titan                                      | B_HE000_ISHI                |
| 5C3 | (Crowd) ???                                           | PRIZE                       |
| 5C4 | (Crowd) Tension Orbs                                  | PRIZE_MU                    |
| 5C5 | (Object) Dancing Figure                               | F_LM660_MATSU               |
| 5C6 | (Object) Case with Corkscrews                         | F_LM680_MATSU               |
| 5C7 | (Object) Drumming Seashells                           | F_LM690_MATSU               |
| 5C8 | (Object) Pen                                          | F_LM720_MATSU               |
| 5C9 | (Object) 3 Big Stage Clams                            | F_LM730_MATSU               |
| 5CA | (Object) Big Stage Clam                               | F_LM740_MATSU               |
| 5CB | (Object) Boat                                         | F_LM750_MATSU               |
| 5CC | (Object) Pyramid                                      | F_LM770_MATSU               |
| 5CD | (Object) 3 Dolphins                                   | F_LM780_MATSU               |
| 5CE | (Boss) Prison Keeper                                  | B_NM100                     |
| 5CF | (Party) Donald (Timeless River)                       | P_WI020                     |
| 5D0 | (Boss) The Experiment                                 | B_NM110                     |
| 5D1 | (NPC) Sora (Pride Lands)                              | H_EX640                     |
| 5D2 | (Object) Kanga's Medicine                             | F_PO590                     |
| 5D3 | (NPC) Sora (KH I) (Shadowed)                          | N_PO110_ISHI                |
| 5D4 | (Object) Jack Sparrow's Compass                       | F_CA710                     |
| 5D5 | (Object) Winnie the Pooh Book (Scratched)             | F_HB650                     |
| 5D6 | (Object) White Curtain                                | F_TT640                     |
| 5D7 | (Object) Sleeping Pod                                 | F_TT710                     |
| 5D8 | (Object) Timeless River Door                          | F_DC580_DC05                |
| 5D9 | (Game Object) ???                                     | F_CA040                     |
| 5DA | (Object) Mansion Basement Door                        | F_TT700                     |
| 5DB | (Object) Roxas' Room Window                           | F_TT800                     |
| 5DC | (Object) Oar                                          | F_CA700                     |
| 5DD | (NPC) Goofy (Space Paranoids)                         | H_ZZ030_TR                  |
| 5DE | (Object) Elizabeth's Arm                              | N_CA080_OKA                 |
| 5DF | (Object) Barbossa's Arm                               | N_CA090_OKA                 |
| 5E0 | (Object) Photo                                        | F_TT520                     |
| 5E1 | (Object) Barbossa's Wine Bottle                       | F_CA580                     |
| 5E2 | (Object) Black Pearl Door                             | F_CA590                     |
| 5E3 | (Object) Black Pearl Chair                            | F_CA600                     |
| 5E4 | (Object) Will's Gun                                   | F_CA560                     |
| 5E5 | (Object) Merlin's House's Door                        | F_HB640                     |
| 5E6 | (Enemy) ???                                           | B_CA060                     |
| 5E7 | (Object) DaggerKnife                                  | F_CA680                     |
| 5E8 | (Object) Jack Sparrow's Gun                           | F_CA640                     |
| 5E9 | (Player) Sora (Carpet Escape)                         | AL14_PLAYER                 |
| 5EA | (Minigame) Carpet (Carpet Escape)                     | AL14_CARPET                 |
| 5EB | (Object) Rope Binding Jack                            | F_CA520                     |
| 5EC | (Object) Rope Binding Sora                            | F_CA750                     |
| 5ED | (Object) Rope Binding Donald                          | F_CA760                     |
| 5EE | (Object) Rope Binding Goofy                           | F_CA770                     |
| 5EF | (Party) Donald (Pride Lands)                          | P_LK020                     |
| 5F0 | (Object) Hollow Bastion Defense System                | F_HB020                     |
|     | <ul><li>00 - Friendly                                 |                             |
|     | <ul><li>01 - Neutral                                  |                             |
|     | <ul><li>02 - Hostile                                  |                             |
| 5F1 | (Object) Pyramid                                      | F_HB670                     |
| 5F2 | (Crowd) Medallion                                     | PRIZE_CA                    |
| 5F3 | (Crowd) Phil's Orbs                                   | PRIZE_HE                    |
| 5F4 | (Crowd) Struggle Orbs                                 | PRIZE_TT                    |
| 5F5 | (Player) Sora (Light Cycle)                           | P_EX100_TR_LIGHTCYCLE       |
| 5F6 | (Crowd) Hunny Orbs                                    | PRIZE_PO                    |
| 5F7 | (NPC) Organization XIII (Hooded)                      | N_EX880                     |
| 5F8 | (Boss) Luxord                                         | B_EX150                     |
| 5F9 | (NPC) Sora (Wisdom Form)                              | H_EX500_MAGF                |
| 5FA | (NPC) Sora (Master Form)                              | H_EX500_TRIF                |
| 5FB | (NPC) Sora (Final Form)                               | H_EX500_ULTF                |
| 5FC | (NPC) Barbossa (Undead)                               | H_CA060                     |
| 5FD | (Object) Heartless Manufactory Door                   | F_HB530                     |
| 5FE | (Object) Xehanort Portrait                            | F_HB520                     |
| 5FF | (Enemy) Luxord's Card                                 | B_EX210                     |
| 600 | (Object) Gopher's Hole                                | F_PO610                     |
| 601 | (Player) Sora (Card Form)                             | M_EX950_CARD                |
| 602 | (Player) Sora (Dice Form)                             | M_EX950_DICE                |
| 603 | (Object) ???                                          | F_TR150                     |
| 604 | (Object) Theater Window                               | F_WI520                     |
| 605 | (Object) Pooh's House Pop-Up                          | F_PO520                     |
| 606 | (RTN) Dusk                                            | M_EX990_RTN                 |
| 607 | (Boss) Grim Reaper                                    | B_CA050                     |
|     | <ul><li>00 - Grim Reaper II                           |                             |
|     | <ul><li>01 - Grim Reaper I                            |                             |
| 608 | (Game Object) "Post" (Reaction Command)               | F_TT060                     |
| 60A | (Object) Dagger                                       | F_CA530                     |
| 611 | (NPC) Luxord (With Cards)                             | H_EX690                     |
| 612 | (Enemy Object) Element Ball (Fire)                    | F_AL070_FIRE                |
| 613 | (Enemy Object) Element Ball (Ice)                     | F_AL070_BLIZZARD            |
| 614 | (Enemy Object) Element Ball (Thunder)                 | F_AL070_THUNDER             |
| 615 | (Object) Mansion Gate                                 | F_TT690                     |
| 616 | (Object) Mansion Gate Lock                            | F_TT810                     |
| 617 | (Object) Sea Salt Ice Cream Bar                       | F_EX580                     |
| 618 | (Crowd) Present Drops                                 | PRIZE_NM                    |
| 61A | (Partner) Treasure Chest (Port Royal) (Bluff)         | F_EX040_SPARROW             |
| 61B | (Party) Goofy (Pride Lands)                           | P_LK030                     |
| 61C | (Partner) Leon                                        | N_HB530_BTL                 |
| 61D | (Minigame) Pooh (A Blustery Rescue)                   | PO06_N_PO010                |
| 61E | (Minigame) ???                                        | PO06_N_PO030                |
| 61F | (NPC) Minnie                                          | H_DC010                     |
| 620 | (Game Object) Junk 2                                  | F_TT120                     |
| 621 | (Object) Pyramid                                      | F_MU600                     |
| 622 | (Boss) Xigbar                                         | B_EX140                     |
| 623 | (Game Object) Sandstorm (Carpet Escape)               | F_AL100                     |
| 624 | (NPC) Organization XIII (Hooded)                      | N_EX780                     |
| 625 | (Enemy) Bees (100 Acre Woods)                         | F_PO090                     |
| 626 | (Crowd) ???                                           | M_EX660_E_CROWD             |
| 627 | (Large Enemy) Bolt Tower                              | M_EX800                     |
| 628 | (Large Enemy) Bolt Tower Swarm                        | M_EX800_RAW                 |
| 629 | (Object) Munny Pouch                                  | F_TT590                     |
| 62A | (Boss) Volcanic Lord                                  | B_AL100_1ST                 |
| 62B | (Boss) Blizzard Lord                                  | B_AL100_2ND                 |
| 62C | (Object) Ansem's Room Chair                           | F_HB590                     |
| 638 | (Object) Camera                                       | F_TT510                     |
| 639 | (Enemy) Jafar's Water Clone                           | N_AL070_BTL                 |
| 63A | (Enemy) ???                                           | F_AL080                     |
| 63B | (Object) Black Pearl Back Windows                     | F_CA790                     |
| 63C | (Boss) Riku                                           | N_EX940_BTL                 |
| 63D | (NPC) Organization XIII (Hooded)                      | N_EX840                     |
| 63E | (NPC) Organization XIII (Hooded)                      | N_EX940                     |
| 63F | (Object) Medallion Chest                              | F_CA690                     |
| 640 | (Enemy Object) Marketstall (Genie Jafar)              | F_AL140                     |
| 641 | (Enemy Object) Wall Debris (Genie Jafar)              | F_AL150                     |
| 642 | (Enemy Object) Building (Genie Jafar)                 | F_AL160                     |
| 643 | (Game Object) ???                                     | F_AL170                     |
| 644 | (Object) Punching Glove (Oogie Boogie) (Invisible)    | F_NM090                     |
| 645 | (Object) Medallions                                   | F_CA780                     |
| 646 | (Boss) Xemnas I                                       | B_EX170                     |
| 647 | (Boss) Past Pete                                      | N_WI010_BTL_VS              |
|     | <ul><li>00 - Without RC                               |                             |
|     | <ul><li>01 - With RC                                  |                             |
| 648 | (Object) Cid's CD                                     | F_HB600                     |
| 649 | (Object) Blue Stone (Goofy's Attacker)                | F_HB510                     |
| 64A | (Boss) Big White Fire (Pete)                          | F_WI010_BOSS                |
| 64C | (Partner) Burning House (Pete)                        | F_WI020_BOSS                |
| 64D | (Object) Mufasa's Spirit                              | F_LK560                     |
| 64E | (Object) DiZ's Machine                                | F_EH520                     |
| 64F | (Object) Hayner's Letter                              | F_TT660                     |
| 650 | (Object) Medal                                        | F_TT670                     |
| 651 | (Object) Champion Belt                                | F_TT680                     |
| 652 | (Object) Maleficent's Robe                            | F_TT780                     |
| 653 | (Object) White Cube                                   | F_TT870                     |
| 654 | (Partner) Light Cycle Bike                            | F_TR140                     |
| 656 | (Player) Sora (Space Paranoids)                       | P_EX100_TR                  |
| 657 | (Player) Sora (Timeless River)                        | P_EX100_WI                  |
| 658 | (Object) Rope                                         | F_CA540                     |
| 659 | (Object) Diz's Machine's Laser                        | F_EH530                     |
| 65A | (Minigame) ???                                        | PO06_F_PO040                |
| 65B | (Minigame) ???                                        | PO06_F_PO050                |
| 65C | (Minigame) ???                                        | PO06_F_PO060_S              |
| 65D | (Minigame) ???                                        | PO06_F_PO080                |
| 65E | (Minigame) ???                                        | PO07_N_PO010                |
| 65F | (Minigame) ???                                        | PO07_N_PO090                |
| 660 | (Minigame) ???                                        | PO07_F_PO040                |
| 661 | (Minigame) Honey Pot (Hunny Slider)                   | PO07_F_PO080                |
| 662 | (Minigame) ???                                        | PO07_F_PO060_S              |
| 663 | (Minigame) Pooh (Balloon Bounce)                      | PO08_N_PO010                |
| 664 | (Minigame) Balloon S                                  | PO08_F_PO060_S              |
| 665 | (Minigame) Balloon M                                  | PO08_F_PO060_M              |
| 666 | (Minigame) Balloon L                                  | PO08_F_PO060_L              |
| 667 | (Minigame) Balloon XL                                 | PO08_F_PO060_X              |
| 669 | (Player) Sora (Valor Form) (Space Paranoids)          | P_EX100_TR_BTLF             |
| 66A | (Player) Sora (Valor Form) (Timeless River)           | P_EX100_WI_BTLF             |
| 66B | (Player) Sora (Wisdom Form) (Space Paranoids)         | P_EX100_TR_MAGF             |
| 66C | (Player) Sora (Wisdom Form) (Timeless River)          | P_EX100_WI_MAGF             |
| 66D | (Player) Sora (Master Form) (Space Paranoids)         | P_EX100_TR_TRIF             |
| 66E | (Player) Sora (Master Form) (Timeless River)          | P_EX100_WI_TRIF             |
| 66F | (Player) Sora (Final Form) (Space Paranoids)          | P_EX100_TR_ULTF             |
| 670 | (Player) Sora (Final Form)(Timeless River)            | P_EX100_WI_ULTF             |
| 671 | (Player) Sora (Anti Form) (Space Paranoids)           | P_EX100_TR_HTLF             |
| 672 | (Player) Sora (Anti Form) (Timeless River)            | P_EX100_WI_HTLF             |
| 673 | (NPC) Xigbar                                          | H_EX570                     |
| 674 | (NPC) Organization XIII (Hooded)                      | N_EX870                     |
| 675 | (NPC) Raijin                                          | N_EX580                     |
| 676 | (NPC) Fujin                                           | N_EX590                     |
| 677 | (Object) ???                                          | F_NM150                     |
| 678 | (Enemy) Seifer                                        | N_EX570_BTL                 |
|     | <ul><li>01 - Tutorial                                 |                             |
|     | <ul><li>02 - Day 1                                    |                             |
|     | <ul><li>03 - Day 4                                    |                             |
|     | <ul><li>04 - Day 5                                    |                             |
|     | <ul><li>05 - Struggle                                 |                             |
| 679 | (Game Object) Crooked Ascension Platform              | F_EH000                     |
| 67A | (Game Object) Crooked Ascension Exit                  | F_EH010                     |
| 67B | (Game Object) Crooked Ascension Walls                 | F_EH020                     |
| 67C | (Game Object) ???                                     | F_EH030                     |
| 67D | (Object) ???                                          | F_EH040                     |
| 67E | (Object) Medallion Chest (Shadowed)                   | F_CA570                     |
| 67F | (Object) Black Pearl Door                             | F_CA620                     |
| 680 | (Object) Goddess of Fate Cup Trophy                   | F_HE770                     |
| 681 | (Object) Cerberus Cup Trophy                          | F_HE780                     |
| 682 | (Object) Titan Cup Trophy                             | F_HE790                     |
| 683 | (Object) Hades Paradox Cup Trophy                     | F_HE800                     |
| 684 | (Object) Yen Sid's Tower Door                         | F_TT730                     |
| 685 | (RTN) Hayner                                          | N_EX500_MONEY_RTN           |
| 686 | (Enemy) Fiery Globe Swarm                             | M_AL020_FIRE_RAW            |
| 687 | (Enemy) Icy Cube Swarm                                | M_AL020_ICEE_RAW            |
| 688 | (Partner) Cloud                                       | N_HB550_BTL                 |
| 689 | (Enemy) Fiery Globe (Volcanic Lord)                   | M_AL020_FIRE2               |
| 68A | (Enemy) Icy Cube (Blizzard Lord)                      | M_AL020_ICEE2               |
| 68B | (Enemy) Magnum Loader (White)                         | M_EX600_LC                  |
| 68C | (Object) Guardian Statue                              | F_AL000_DUMMY               |
| 68D | (NPC) Leon                                            | H_HB530                     |
| 68E | (NPC) Cloud                                           | H_HB550                     |
| 68F | (Player) Sora (No Keyblade)                           | DEAD_BOSS                   |
| 690 | (NPC) Seifer                                          | H_EX770                     |
| 691 | (Object) Wildebeest Stampede                          | N_LK130_MATSU               |
| 692 | (Object) Yen Sid's Chair                              | F_TT740                     |
| 694 | (Object) Yen Sid's Wardrobe Door                      | F_TT830                     |
| 695 | (NPC) Sora (Space Paranoids)                          | H_EX500_TR                  |
| 696 | (NPC) Sora (Valor Form) (Space Paranoids)             | H_EX500_TR_BTLF             |
| 697 | (NPC) Sora (Wisdom Form) (Space Paranoids)            | H_EX500_TR_MAGF             |
| 698 | (NPC) Sora (Master Form) (Space Paranoids)            | H_EX500_TR_TRIF             |
| 69A | (NPC) Sora (Final Form) (Space Paranoids)             | H_EX500_TR_ULTF             |
| 69B | (Object) Yen Sid's Book                               | F_TT750                     |
| 69C | (Object) DTD Drawing                                  | F_HB680                     |
| 69D | (Object) Membership Card                              | F_HB690                     |
| 69E | (Weapon) Kingdom Key (Timeless River)                 | W_EX010_WI                  |
| 69F | (Weapon) Mage's Staff (Timeless River)                | W_EX020_WI                  |
| 6A0 | (Weapon) Knight's Shield (Timeless River)             | W_EX030_WI                  |
| 6A2 | (Minigame) Tigger (Balloon Bounce)                    | PO08_N_PO020                |
| 6A3 | (Minigame) Roo (Balloon Bounce)                       | PO08_N_PO070                |
| 6AE | (NPC) Organization XIII (Hooded)                      | N_EX860                     |
| 6AF | (Game Object) Junk 3                                  | F_TT130                     |
| 6B0 | (Partner) Yuffie                                      | N_HB580_BTL                 |
| 6B1 | (NPC) Ansem the Wise                                  | N_EX910                     |
| 6B2 | (NPC) Yen Sid                                         | H_TT010                     |
| 6B3 | (Partner) Tifa                                        | N_HB570_BTL                 |
| 6B4 | (Pause Dummy) Sora                                    | P_EX100_MEMO                |
| 6B5 | (Enemy) Magnum Loader                                 | M_EX600_LC_ATK              |
| 6B6 | (Enemy) Magnum Loader                                 | M_EX600_LC_CHG              |
| 6B7 | (Enemy) Magnum Loader                                 | M_EX600_LC_GRD              |
| 6B8 | (Object) The Black Pearl (Firing)                     | F_CA000                     |
| 6B9 | (Object) "Cannon Ball" (Reaction Command)             | F_CA010                     |
| 6BA | (Boss) Boat Pete                                      | N_EX760_BTL_WILLY           |
| 6BB | (Boss) Pete I (Megara)                                | N_EX760_BTL_MEGARA          |
| 6BC | (Boss) Pete I (Hercules)                              | N_EX760_BTL_HERCULES        |
| 6BD | (Object) Lilliput Tower                               | F_WI560                     |
| 6BE | (Player) Sora (No Keyblade)                           | LAST_GIMMICK                |
| 6BF | (Enemy) Berserker Claymore                            | M_EX850                     |
| 6C0 | (Enemy) Sora (Dice Form)                              | M_EX860                     |
| 6C1 | (Player) Sora (KH I)                                  | P_EX120                     |
| 6C2 | (Partner) Eeyore                                      | N_PO040_BTL                 |
| 6C3 | (Partner) Tigger                                      | N_PO020_BTL                 |
| 6C4 | (Partner) Piglet                                      | N_PO030_BTL                 |
| 6C5 | (Partner) Roo                                         | N_PO070_BTL                 |
| 6C6 | (NPC) Ansem the Wise                                  | H_EX730                     |
| 6C7 | (NPC) Selphie                                         | H_DI500                     |
| 6C8 | (Summon) Chicken Little                               | P_EX350                     |
| 6C9 | (Boss) Saix                                           | B_EX160                     |
| 6CA | (Game Object) Spooky Cave Crystal                     | F_HE020_PO                  |
| 6CB | (NPC) Xemnas                                          | H_EX660                     |
| 6CC | (Object) Medallion Chest (Grim Reaper) (Invisible)    | F_CA690_BTL                 |
| 6CD | (Enemy Object) !!!                                    | F_TR040                     |
| 6CE | (Partner) Pooh (The Hunny Pot)                        | N_PO010_BTL                 |
| 6CF | (NPC) Saix                                            | H_EX680                     |
| 6D0 | (NPC) Rapid Thruster Swarm                            | N_MU100                     |
| 6D1 | (Object) Scene of Fire Door                           | F_WI511                     |
| 6D2 | (Object) Lilliput Door                                | F_WI512                     |
| 6D3 | (Object) Construction Site Door                       | F_WI513                     |
| 6D7 | (Game Object) ???                                     | F_CA060_MEDAL               |
| 6D8 | (Object) Sunset Terrace Train                         | F_TT620                     |
| 6D9 | (Object) Sunset Terrace Train Door                    | F_TT630                     |
| 6DA | (Object) Sunset Terrace Train Door                    | F_TT631                     |
| 6DB | (Partner) ???                                         | P_TR010                     |
| 6DC | (Object) Honey Pot (The Hunny Pot)                    | F_PO080                     |
| 6DD | (NPC) Sora (KH I)                                     | H_EX790                     |
| 6DE | (Game Object) Lilliput Tower (Pete)                   | F_WI060_PETE                |
| 6DF | (Game Object) Construction Platform (Pete)            | F_WI360_PETE                |
| 6E0 | (Enemy) Fortuneteller (Carpet Escape) (Enemy)         | M_EX620_AL                  |
| 6E1 | (Object) Nothing                                      | F_WI570                     |
| 6E2 | (Large Boss) MCP                                      | B_TR020                     |
| 6E3 | (Object) Crayon (Outline)                             | F_TT650                     |
| 6E4 | (Object) Sketchbook                                   | F_TT850                     |
| 6E5 | (Enemy Object) Building (Before Core)                 | F_EH050                     |
| 6E6 | (Enemy Object) Floating (Armor Xemnas II)             | F_EH060                     |
| 6E7 | (Object) Piglet's House Pop-up                        | F_PO530                     |
| 6E8 | (Object) Rabbit's House Pop-up                        | F_PO540                     |
| 6E9 | (Object) Kanga's House Pop-up                         | F_PO550                     |
| 6EA | (Object) Spooky Cave Pop-up                           | F_PO560                     |
| 6EB | (Object) Starry Hill Pop-up                           | F_PO570                     |
| 6EC | (Object) Jiminy's Journal                             | F_TT720                     |
| 6ED | (Object) ???                                          | F_PO030                     |
| 6EE | (Large Enemy) Graveyard                               | M_EX790_HALLOWEEN           |
| 6EF | (Large Enemy) Graveyard (Halloween Town)              | M_EX790_HALLOWEEN_NM        |
| 6F0 | (Large Enemy) Toy Soldier                             | M_EX790_CHRISTMAS           |
| 6F1 | (Large Enemy) Toy Soldier (Halloween Town)            | M_EX790_CHRISTMAS_NM        |
| 6F2 | (Boss) Sephiroth (Freeze)                             | N_HB590_BTL                 |
| 6F3 | (Weapon) Kingdom Key (Space Paranoids)                | W_EX010_TR                  |
| 6F4 | (Weapon) Mage's Staff (Space Paranoids)               | W_EX020_TR                  |
| 6F5 | (Weapon) Knight's Shield (Space Paranoids)            | W_EX030_TR                  |
| 6F6 | (Object) MCP's Face                                   | F_TR570                     |
| 6F7 | (Object) Steering Wheel                               | F_CA800                     |
| 6F8 | (Object) Flower Petals                                | F_LK530                     |
| 6F9 | (Object) Rafiki's Bowl                                | F_LK540                     |
| 6FA | (Enemy) Saix's Claymore                               | B_EX220                     |
| 6FB | (Object) Stones                                       | F_LK510                     |
| 6FC | (Object) Tree                                         | F_LK520                     |
| 6FD | (Object) Rafiki's Bowl with Paint                     | F_LK550                     |
| 6FE | (Object) Mufasa                                       | F_LK561                     |
| 701 | (Object) Photo 1                                      | F_TT521                     |
| 702 | (Object) Photo 2                                      | F_TT522                     |
| 703 | (Object) Photo 3                                      | F_TT523                     |
| 704 | (Object) Photo 4                                      | F_TT524                     |
| 705 | (Object) Photo 5                                      | F_TT525                     |
| 70F | (Object) Dataspace Monitor                            | F_TR160                     |
| 710 | (Boss) The Experiment (Head)                          | B_NM110_HEAD                |
| 711 | (Boss) The Experiment (Left Hand)                     | B_NM110_L_ARM               |
| 712 | (Boss) The Experiment (Right Hand)                    | B_NM110_R_ARM               |
| 714 | (Object) Simba                                        | F_LK562                     |
| 715 | (NPC) Sora (Halloween Town)                           | H_EX500_NM                  |
| 716 | (NPC) Sora (Valor Form) (Halloween Town)              | H_EX500_NM_BTLF             |
| 717 | (NPC) Sora (Wisdom Form) (Halloween Town)             | H_EX500_NM_MAGF             |
| 718 | (NPC) Sora (Master Form) (Halloween Town)             | H_EX500_NM_TRIF             |
| 719 | (NPC) Sora (Final Form) (Halloween Town)              | H_EX500_NM_ULTF             |
| 71A | (NPC) Roxas (Coat)                                    | N_EX830                     |
| 71B | (RTN) Twilight Town Mail Delivery Lady                | N_EX690_TT_A_SKATE_RTN      |
| 71C | (Object) Construction Platform                        | F_WI580                     |
| 71D | (Crowd) Bolt Tower + Rapid Thruster Swarm             | M_EX800_CROWD               |
| 71E | (Object) Living Bag                                   | F_TT110                     |
| 723 | (Enemy) Trick Ghost (Halloween Town)                  | M_EX500_NM                  |
| 724 | (Enemy) Aeroplane (Timeless River)                    | M_EX540_WI                  |
| 725 | (Enemy) Minute Bomb (Timeless River)                  | M_EX550_WI                  |
| 726 | (Enemy) Hammer Frame (Timeless River)                 | M_EX560_WI                  |
| 727 | (Large Enemy) Hot Rod (Timeless River)                | M_EX640_WI                  |
| 728 | (Enemy) Cannon Gun (Space Paranoids)                  | M_EX650_TR                  |
| 729 | (Enemy) Driller Mole (Halloween Town)                 | M_EX700_NM                  |
| 72A | (Enemy) Emerald Blues (Halloween Town)                | M_EX120_NM                  |
| 72B | (Enemy) Bookmaster (Space Paranoids)                  | M_EX530_TR                  |
| 72C | (Enemy) Neoshadow (Halloween Town)                    | M_EX420_NM                  |
| 72D | (Enemy) Creeper Plant (Halloween Town)                | M_EX750_NM                  |
| 72E | (Enemy) Soldier (Halloween Town)                      | M_EX010_NM                  |
| 72F | (Enemy) Soldier (Space Paranoids)                     | M_EX010_TR                  |
| 730 | (Enemy) Shadow (Timeless River)                       | M_EX020_WI                  |
| 731 | (Enemy) Shadow Swarm (Halloween Town)                 | M_EX020_NM_RAW              |
| 732 | (Enemy) Shadow Swarm (Timeless River)                 | M_EX020_WI_RAW              |
| 733 | (Enemy) Rapid Thruster (Timeless River)               | M_EX660_WI                  |
| 735 | (Enemy) Armored Knight (Halloween Town)               | M_EX760_NM                  |
| 737 | (Enemy) Surveillance Robot (Space Paranoids)          | M_EX770_TR                  |
| 739 | (Enemy) Soldier (Timeless River)                      | M_EX010_WI                  |
| 73A | (NPC) Riku (Blindfolded)                              | N_EX950                     |
| 73B | (Weapon) Struggle Sword                               | W_EX010_W0                  |
| 73C | (Enemy) Emerald Blues (Space Paranoids)               | M_EX120_TR                  |
| 742 | (RTN) Riku (Ansem)                                    | N_EX900_RTN                 |
| 743 | (RTN) Kairi                                           | N_EX560_RTN                 |
| 744 | (Object) ???                                          | F_EH550                     |
| 745 | (RTN) Mickey                                          | P_EX220_RTN                 |
| 746 | (RTN) Hollow Bastion Item Shop Boy                    | N_EX650_HB_ITEM_RTN         |
| 747 | (RTN) Hollow Bastion Armor Shop Guy                   | N_EX680_HB_PROTECT_RTN      |
| 748 | (RTN) Twilight Town Item Shop Boy                     | N_EX650_TT_ITEM_RTN         |
| 749 | (RTN) Twilight Town Armor Shop Guy                    | N_EX680_TT_PROTECT_RTN      |
| 74A | (Crowd) Nothing                                       | M_EX800_E_CROWD             |
| 74B | (Crowd) Data Orbs                                     | PRIZE_TR                    |
| 74C | (Object) Gummi Ship                                   | F_TT760                     |
| 74D | (RTN) Belle (Sitting)                                 | N_BB010_SIT_RTN             |
| 74E | (RTN) Will Turner (Sitting)                           | N_CA020_SIT_RTN             |
| 74F | (RTN) Hercules (Sitting)                              | N_HE010_SIT_RTN             |
| 750 | (RTN) Sally (Sitting)                                 | N_NM010_SIT_RTN             |
| 751 | (RTN) Cid (Sitting)                                   | N_HB540_SIT_RTN             |
| 752 | (RTN) Red Rag                                         | F_NM570                     |
| 753 | (Enemy) Strafer Swarm                                 | M_EX610_RAW                 |
| 754 | (Enemy) Shadow Roxas                                  | P_EX130                     |
| 756 | (Game Object) Rock                                    | F_HE020_PETE                |
| 757 | (Partner) Boy 1                                       | N_EX650_BTL1                |
| 758 | (Partner) Girl 1                                      | N_EX670_BTL1                |
| 759 | (Object) Bailey Gate                                  | F_HB540                     |
| 75C | (Boss) Pyramid                                        | B_LK130                     |
| 75D | (NPC) Mickey                                          | H_EX610                     |
| 75E | (Game Object) ???                                     | F_AL110                     |
| 75F | (Enemy) Hook Bat (Agrabah)                            | M_EX520_AL                  |
| 760 | (Enemy) Crimson Jazz (Agrabah)                        | M_EX130_AL                  |
| 761 | (Enemy) Rapid Thruster (Agrabah)                      | M_EX660_AL                  |
| 762 | (Partner) Man 1                                       | N_EX680_BTL1                |
| 763 | (Partner) Woman 1                                     | N_EX690_BTL1                |
| 764 | (Partner) Mickey                                      | P_EX230                     |
| 765 | (Object) Altar of Naught                              | F_EH560                     |
| 767 | (Large Boss) Dragon Xemnas (Armor Xemnas II)          | B_EX180                     |
| 768 | (Large Boss) World of Nothingness                     | B_EX240                     |
| 769 | (Weapon) Star Seeker                                  | W_EX010_30                  |
| 76A | (Weapon) Hidden Dragon                                | W_EX010_40                  |
| 76B | (Weapon) Hero's Crest                                 | W_EX010_50                  |
| 76C | (Weapon) Monochrome                                   | W_EX010_60                  |
| 76D | (Weapon) Follow the Wind                              | W_EX010_70                  |
| 76E | (Weapon) Circle of Life                               | W_EX010_80                  |
| 76F | (Weapon) Photon Debugger                              | W_EX010_90                  |
| 770 | (Weapon) Gullwing                                     | W_EX010_A0                  |
| 771 | (Weapon) Rumbling Rose                                | W_EX010_B0                  |
| 772 | (Weapon) Guardian Soul                                | W_EX010_C0                  |
| 773 | (Weapon) Wishing Lamp                                 | W_EX010_D0                  |
| 774 | (Weapon) Decisive Pumpkin                             | W_EX010_E0                  |
| 775 | (Weapon) Sleeping Lion                                | W_EX010_F0                  |
| 776 | (Weapon) Sweet Memories                               | W_EX010_G0                  |
| 777 | (Weapon) Mysterious Abyss                             | W_EX010_H0                  |
| 778 | (Weapon) Fatal Crest                                  | W_EX010_J0                  |
| 779 | (Weapon) Bond of Flame                                | W_EX010_K0                  |
| 77A | (Weapon) Fenrir                                       | W_EX010_M0                  |
| 77B | (Weapon) Ultima Weapon                                | W_EX010_N0                  |
| 77C | (Weapon) Struggle Hammer                              | W_EX010_U0                  |
| 77D | (Weapon) Struggle Wand                                | W_EX010_V0                  |
| 77E | (Weapon) Star Seeker (Halloween Town)                 | W_EX010_30_NM               |
| 77F | (Weapon) Hidden Dragon (Halloween Town)               | W_EX010_40_NM               |
| 780 | (Weapon) Hero's Crest (Halloween Town)                | W_EX010_50_NM               |
| 781 | (Weapon) Monochrome (Halloween Town)                  | W_EX010_60_NM               |
| 782 | (Weapon) Follow the Wind (Halloween Town)             | W_EX010_70_NM               |
| 783 | (Weapon) Circle of Life (Halloween Town)              | W_EX010_80_NM               |
| 784 | (Weapon) Photon Debugger (Halloween Town)             | W_EX010_90_NM               |
| 785 | (Weapon) Gull Wing (Halloween Town)                   | W_EX010_A0_NM               |
| 786 | (Weapon) Rumbling Rose (Halloween Town)               | W_EX010_B0_NM               |
| 787 | (Weapon) Guardian Soul (Halloween Town)               | W_EX010_C0_NM               |
| 788 | (Weapon) Wishing Lamp (Halloween Town)                | W_EX010_D0_NM               |
| 789 | (Weapon) Decisive Pumpkin (Halloween Town)            | W_EX010_E0_NM               |
| 78A | (Weapon) Sleeping Lion (Halloween Town)               | W_EX010_F0_NM               |
| 78B | (Weapon) Sweet Memories (Halloween Town)              | W_EX010_G0_NM               |
| 78C | (Weapon) Mysterious Abyss (Halloween Town)            | W_EX010_H0_NM               |
| 78D | (Weapon) Fatal Crest (Halloween Town)                 | W_EX010_J0_NM               |
| 78E | (Weapon) Bond of Flame (Halloween Town)               | W_EX010_K0_NM               |
| 78F | (Weapon) Fenrir (Halloween Town)                      | W_EX010_M0_NM               |
| 790 | (Weapon) Ultima Weapon (Halloween Town)               | W_EX010_N0_NM               |
| 791 | (Weapon) Oathkeeper (Space Paranoids)                 | W_EX010_10_TR               |
| 792 | (Weapon) Oblivion (Space Paranoids)                   | W_EX010_20_TR               |
| 793 | (Weapon) Star Seeker (Space Paranoids)                | W_EX010_30_TR               |
| 794 | (Weapon) Hidden Dragon (Space Paranoids)              | W_EX010_40_TR               |
| 795 | (Weapon) Hero's Crest (Space Paranoids)               | W_EX010_50_TR               |
| 796 | (Weapon) Monochrome (Space Paranoids)                 | W_EX010_60_TR               |
| 797 | (Weapon) Follow the Wind (Space Paranoids)            | W_EX010_70_TR               |
| 798 | (Weapon) Circle of Life (Space Paranoids)             | W_EX010_80_TR               |
| 799 | (Weapon) Photon Debugger (Space Paranoids)            | W_EX010_90_TR               |
| 79A | (Weapon) Gull Wing (Space Paranoids)                  | W_EX010_A0_TR               |
| 79B | (Weapon) Rumbling Rose (Space Paranoids)              | W_EX010_B0_TR               |
| 79C | (Weapon) Guardian Soul (Space Paranoids)              | W_EX010_C0_TR               |
| 79D | (Weapon) Wishing Lamp (Space Paranoids)               | W_EX010_D0_TR               |
| 79E | (Weapon) Decisive Pumpkin (Space Paranoids)           | W_EX010_E0_TR               |
| 79F | (Weapon) Sleeping Lion (Space Paranoids)              | W_EX010_F0_TR               |
| 7A0 | (Weapon) Sweet Memories (Space Paranoids)             | W_EX010_G0_TR               |
| 7A1 | (Weapon) Mysterious Abyss (Space Paranoids)           | W_EX010_H0_TR               |
| 7A2 | (Weapon) Fatal Crest (Space Paranoids)                | W_EX010_J0_TR               |
| 7A3 | (Weapon) Bond of Flame (Space Paranoids)              | W_EX010_K0_TR               |
| 7A4 | (Weapon) Fenrir (Space Paranoids)                     | W_EX010_M0_TR               |
| 7A5 | (Weapon) Ultima Weapon (Space Paranoids)              | W_EX010_N0_TR               |
| 7A6 | (Weapon) Oathkeeper (Timeless River)                  | W_EX010_10_WI               |
| 7A7 | (Weapon) Oblivion (Timeless River)                    | W_EX010_20_WI               |
| 7A8 | (Weapon) Star Seeker (Timeless River)                 | W_EX010_30_WI               |
| 7A9 | (Weapon) Hidden Dragon (Timeless River)               | W_EX010_40_WI               |
| 7AA | (Weapon) Hero's Crest (Timeless River)                | W_EX010_50_WI               |
| 7AB | (Weapon) Monochrome (Timeless River)                  | W_EX010_60_WI               |
| 7AC | (Weapon) Follow the Wind (Timeless River)             | W_EX010_70_WI               |
| 7AD | (Weapon) Circle of Life (Timeless River)              | W_EX010_80_WI               |
| 7AE | (Weapon) Photon Debugger (Timeless River)             | W_EX010_90_WI               |
| 7AF | (Weapon) Gull Wing (Timeless River)                   | W_EX010_A0_WI               |
| 7B0 | (Weapon) Rumbling Rose (Timeless River)               | W_EX010_B0_WI               |
| 7B1 | (Weapon) Guardian Soul (Timeless River)               | W_EX010_C0_WI               |
| 7B2 | (Weapon) Wishing Lamp (Timeless River)                | W_EX010_D0_WI               |
| 7B3 | (Weapon) Decisive Pumpkin (Timeless River)            | W_EX010_E0_WI               |
| 7B4 | (Weapon) Sleeping Lion (Timeless River)               | W_EX010_F0_WI               |
| 7B5 | (Weapon) Sweet Memories (Timeless River)              | W_EX010_G0_WI               |
| 7B6 | (Weapon) Mysterious Abyss (Timeless River)            | W_EX010_H0_WI               |
| 7B7 | (Weapon) Fatal Crest (Timeless River)                 | W_EX010_J0_WI               |
| 7B8 | (Weapon) Bond of Flame (Timeless River)               | W_EX010_K0_WI               |
| 7B9 | (Weapon) Fenrir (Timeless River)                      | W_EX010_M0_WI               |
| 7BA | (Weapon) Ultima Weapon (Timeless River)               | W_EX010_N0_WI               |
| 7BB | (Weapon) Save the Queen                               | W_EX020_A0                  |
| 7BC | (Weapon) Save the Queen (Halloween Town)              | W_EX020_A0_NM               |
| 7BD | (Weapon) Hammer Staff (Space Paranoids)               | W_EX020_10_TR               |
| 7BE | (Weapon) Victory Bell (Space Paranoids)               | W_EX020_20_TR               |
| 7BF | (Weapon) Meteor Staff (Space Paranoids)               | W_EX020_30_TR               |
| 7C0 | (Weapon) Comet Staff (Space Paranoids)                | W_EX020_40_TR               |
| 7C1 | (Weapon) Lord's Broom (Space Paranoids)               | W_EX020_50_TR               |
| 7C2 | (Weapon) Wisdom Wand (Space Paranoids)                | W_EX020_60_TR               |
| 7C3 | (Weapon) Rising Dragon (Space Paranoids)              | W_EX020_70_TR               |
| 7C4 | (Weapon) Nobody Lance (Space Paranoids)               | W_EX020_80_TR               |
| 7C5 | (Weapon) Shaman's Relic (Space Paranoids)             | W_EX020_90_TR               |
| 7C6 | (Weapon) Save the Queen (Space Paranoids)             | W_EX020_A0_TR               |
| 7C7 | (Weapon) Hammer Staff (Timeless River)                | W_EX020_10_WI               |
| 7C8 | (Weapon) Victory Bell (Timeless River)                | W_EX020_20_WI               |
| 7C9 | (Weapon) Meteor Staff (Timeless River)                | W_EX020_30_WI               |
| 7CA | (Weapon) Comet Staff (Timeless River)                 | W_EX020_40_WI               |
| 7CB | (Weapon) Lord's Broom (Timeless River)                | W_EX020_50_WI               |
| 7CC | (Weapon) Wisdom Wand (Timeless River)                 | W_EX020_60_WI               |
| 7CD | (Weapon) Rising Dragon (Timeless River)               | W_EX020_70_WI               |
| 7CE | (Weapon) Nobody Lance (Timeless River)                | W_EX020_80_WI               |
| 7CF | (Weapon) Shaman's Relic (Timeless River)              | W_EX020_90_WI               |
| 7D0 | (Weapon) Save the Queen (Timeless River)              | W_EX020_A0_WI               |
| 7D1 | (Weapon) Save the King                                | W_EX030_A0                  |
| 7D2 | (Weapon) Save the King (Halloween Town)               | W_EX030_A0_NM               |
| 7D3 | (Weapon) Adamant Shield (Space Paranoids)             | W_EX030_10_TR               |
| 7D4 | (Weapon) Chain Gear (Space Paranoids)                 | W_EX030_20_TR               |
| 7D5 | (Weapon) Ogre Shield (Space Paranoids)                | W_EX030_30_TR               |
| 7D6 | (Weapon) Falling Star (Space Paranoids)               | W_EX030_40_TR               |
| 7D7 | (Weapon) Dreamcloud (Space Paranoids)                 | W_EX030_50_TR               |
| 7D8 | (Weapon) Knight Defender (Space Paranoids)            | W_EX030_60_TR               |
| 7D9 | (Weapon) Genji Shield (Space Paranoids)               | W_EX030_70_TR               |
| 7DA | (Weapon) Akashic Record (Space Paranoids)             | W_EX030_80_TR               |
| 7DB | (Weapon) Nobody Guard (Space Paranoids)               | W_EX030_90_TR               |
| 7DC | (Weapon) Save the King (Space Paranoids)              | W_EX030_A0_TR               |
| 7DD | (Weapon) Adamant Shield (Timeless River)              | W_EX030_10_WI               |
| 7DE | (Weapon) Chain Gear (Timeless River)                  | W_EX030_20_WI               |
| 7DF | (Weapon) Ogre Shield (Timeless River)                 | W_EX030_30_WI               |
| 7E0 | (Weapon) Falling Star (Timeless River)                | W_EX030_40_WI               |
| 7E1 | (Weapon) Dreamcloud (Timeless River)                  | W_EX030_50_WI               |
| 7E2 | (Weapon) Knight Defender (Timeless River)             | W_EX030_60_WI               |
| 7E3 | (Weapon) Genji Shield (Timeless River)                | W_EX030_70_WI               |
| 7E4 | (Weapon) Akashic Record (Timeless River)              | W_EX030_80_WI               |
| 7E5 | (Weapon) Nobody Guard (Timeless River)                | W_EX030_90_WI               |
| 7E6 | (Weapon) Save The King (Timeless River)               | W_EX030_A0_WI               |
| 7E7 | (Object) ???                                          | F_EX554                     |
| 7E8 | (Object) The Moon with Sora                           | F_PO700                     |
| 7E9 | (Enemy) Large Body (Timeless River)                   | M_EX050_WI                  |
| 7EA | (RTN) Cat                                             | N_EX730_TUTORIAL_RTN        |
| 7EB | (Partner) Boy 2                                       | N_EX650_BTL2                |
| 7EC | (Partner) Girl 2                                      | N_EX670_BTL2                |
| 7ED | (Partner) Man 3                                       | N_EX680_BTL2                |
| 7EE | (Partner) Woman 3                                     | N_EX690_BTL2                |
| 7EF | (Minigame) ???                                        | PO06_F_PO010                |
| 7F0 | (Minigame) ???                                        | PO06_F_PO020                |
| 7F1 | (Minigame) ???                                        | PO07_F_PO070_S              |
| 7F2 | (Minigame) ???                                        | PO07_F_PO070_M              |
| 7F3 | (Minigame) ???                                        | PO07_F_PO070_L              |
| 7F5 | (Summon) Genie                                        | P_AL010                     |
| 7F8 | (Partner) Bailey Gate (Invisible)                     | F_HB030                     |
| 7FB | (Enemy) Volcanic Lord's Lava Pool                     | B_AL110                     |
| 7FC | (Enemy) Blizzard Lord's Ice Spike                     | B_AL120                     |
| 7FD | (Object) ???                                          | F_TR170                     |
| 7FE | (NPC) Riku (Ansem)                                    | H_EX720                     |
| 7FF | (RTN) Organization XIII (Hooded)                      | N_EX770_RTN                 |
| 800 | (RTN) Jack Skellington                                | P_NM000_RTN                 |
| 801 | (Object) Stick                                        | F_TT580                     |
| 802 | (NPC) Donald (Red) (Space Paranoids)                  | P_EX020_TR_TSURU            |
| 806 | (Minigame) Small Points                               | PO07_PRIZE_S                |
| 807 | (Minigame) Medium Points                              | PO07_PRIZE_M                |
| 808 | (Minigame) Large Points                               | PO07_PRIZE_L                |
| 80A | (RTN) Jack Sparrow (Undead)                           | P_CA000_SKL_RTN             |
| 80B | (RTN) Donald (Halloween Town)                         | P_EX020_NM_RTN              |
| 80C | (RTN) Goofy (Halloween Town)                          | P_EX030_NM_RTN              |
| 80D | (RTN) Donald (Timeless River)                         | P_WI020_RTN                 |
| 80E | (RTN) Goofy (Timeless River)                          | P_WI030_RTN                 |
| 80F | (Crowd) ???                                           | N_LK070_E_CROWD_1           |
| 810 | (Crowd) ???                                           | N_LK070_E_CROWD_2           |
| 811 | (Crowd) ???                                           | N_LK070_E_CROWD_3           |
| 812 | (Boss) Hades (Hades Escape)                           | B_HE030_HE05                |
| 813 | (RTN) Shan Yu                                         | B_MU100_RTN                 |
| 814 | (RTN) Mulan                                           | B_MU000_RTN                 |
| 816 | (Game Object) Skateboard Minigame Checkpoint          | F_TT070                     |
| 817 | (Object) Present 4                                    | F_NM721_ISHIDA              |
| 818 | (Object) Present 5                                    | F_NM741_ISHIDA              |
| 819 | (Party) Riku                                          | P_EH000                     |
| 81A | (Game Object) Skateboard                              | F_TT010_SORA                |
| 81B | (RTN) Carpet                                          | N_AL010_RTN                 |
| 81C | (Large Enemy) Graveyard                               | M_EX790                     |
| 81D | (Party) Jack Sparrow                                  | P_CA000_HUMAN_LOW           |
| 81E | (Party) Jack Sparrow (Undead)                         | P_CA000_LOW                 |
| 81F | (Boss) Xemnas II                                      | B_EX170_LAST                |
|     | <ul><li>00 - Invisible Clone                          |                             |
|     | <ul><li>01 - Normal                                   |                             |
| 820 | (NPC) Kairi                                           | N_EX560                     |
| 821 | (RTN) Dream Sword                                     | F_TT140                     |
| 822 | (RTN) Dream Shield                                    | F_TT150                     |
| 823 | (RTN) Dream Staff                                     | F_TT160                     |
| 824 | (RTN) Struggle Sword                                  | W_EX010_U0_RTN              |
| 825 | (RTN) Struggle Wand                                   | W_EX010_V0_RTN              |
| 826 | (RTN) Struggle Hammer                                 | W_EX010_W0_RTN              |
| 827 | (RTN) Donald (Pride Lands)                            | P_LK020_RTN                 |
| 828 | (RTN) Goofy (Pride Lands)                             | P_LK030_RTN                 |
| 829 | (Object) Twilight Town Station Plaza                  | F_TT860                     |
| 82A | (RTN) Shenzi                                          | B_LK100_00_RTN              |
| 82B | (RTN) Banzai                                          | B_LK100_10_RTN              |
| 82C | (RTN) Ed                                              | B_LK100_20_RTN              |
| 82D | (NPC) Riku                                            | H_EX710                     |
| 82E | (NPC) Riku (Blindfolded)                              | H_EX780                     |
| 82F | (Enemy) Setzer                                        | N_EX600_BTL                 |
| 830 | (Boss) Energy Core                                    | F_EH100                     |
| 831 | (NPC) Pete (Pride Lands)                              | N_LK110_MATSU               |
| 832 | (Partner) ???                                         | P_EX360                     |
| 833 | (Enemy) Scar’s Ghost                                  | B_LK110_PHANTOM             |
| 838 | (Object) Trash Bin                                    | F_TT100                     |
| 839 | (Object) Falling Tower 1                              | F_AL090_01                  |
| 83A | (Object) Falling Tower 2                              | F_AL090_02                  |
| 83B | (Object) Falling Tower 3                              | F_AL090_03                  |
| 83C | (Object) Door to Final Battles                        | F_EH540                     |
| 83D | (Object) Kingdom Hearts                               | F_EH570                     |
| 83E | (Object) Kingdom Hearts (Broken)                      | F_EH580                     |
| 83F | (Partner) Hovercraft (Dragon Xemnas)                  | B_EX270                     |
| 840 | (Player) Sora (Dragon Xemnas)                         | P_EX100_SIDECAR             |
| 841 | (Partner) Nobody Glider (Dragon Xemnas)               | P_EX270_SIDECAR             |
| 842 | (Boss) Saix's Claymore (Armor Xemnas I)               | B_EX280                     |
| 843 | (Boss) Xigbar's Arrowgun (Armor Xemnas I)             | B_EX290                     |
| 844 | (Boss) Demyx's Water Clones (Armor Xemnas I)          | B_EX300                     |
| 845 | (Boss) Xaldin’s Lances (Armor Xemnas I)               | B_EX310                     |
| 846 | (Boss) Axel's Chakram (Armor Xemnas I)                | B_EX320                     |
| 847 | (Boss) Shenzi                                         | B_LK100                     |
| 848 | (Crowd) ???                                           | N_MU060_E_CROWD             |
| 849 | (RTN) Twilight Town Girl 3                            | N_EX690_TT_TUTOR_RTN        |
| 84A | (NPC) Kairi                                           | H_EX700                     |
| 84B | (Object) Ball-Shooting Wall                           | F_TT170                     |
| 84C | (RTN) Axel                                            | B_EX110_RTN                 |
| 84D | (RTN) Xemnas                                          | B_EX170_RTN                 |
| 84E | (RTN) Donald (Space Paranoids)                        | P_EX020_TR_RTN              |
| 84F | (RTN) Goofy (Space Paranoids)                         | P_EX030_TR_RTN              |
| 850 | (Object) Mysterious Tower Train                       | F_TT600_10                  |
| 851 | (Object) Sunset Terrace Train                         | F_TT620_10                  |
| 852 | (RTN) Zero                                            | N_NM030_RTN                 |
| 853 | (Object) Mysterious Tower Train Door                  | F_TT611                     |
| 854 | (Treasure) Small Chest (Pride Lands)                  | F_EX050                     |
| 855 | (Treasure) Large Chest (Pride Lands)                  | F_EX060                     |
| 856 | (Object) Small Gold Urn                               | F_HE030_S_FREE              |
| 857 | (Object) Large Gold Urn                               | F_HE030_L_FREE              |
| 858 | (Large Boss) ???                                      | B_EX340                     |
| 859 | (Crowd) Underdrome Cup Points                         | PRIZE_COLOSSEUM             |
| 85A | (Enemy) Bees (Twilight Town)                          | F_PO090_TT                  |
| 85B | (Enemy) Bees (Bumble Buster)                          | F_PO090_ETC                 |
| 85C | (Boss) Armor Xemnas                                   | B_EX260                     |
|     | <ul><li>00 - Armor Xemnas II                          |                             |
|     | <ul><li>01 - Armor Xemnas I                           |                             |
| 85D | (RTN) Jack Skellington (Christmas Town)               | P_NM000_SANTA_RTN           |
| 85E | (Treasure) Small Chest (Christmas Town)               | F_EX030_NM_XMAS             |
| 85F | (Treasure) Large Chest (Christmas Town)               | F_EX040_NM_XMAS             |
| 860 | (Large Boss) Dragon Xemnas' Wings                     | B_EX250                     |
| 861 | (Partner) ???                                         | P_EH010                     |
| 862 | (NPC) Cockpit                                         | WM_COCKPIT                  |
| 863 | (NPC) Hangar                                          | WM_HANGAR                   |
| 864 | (Object) Pyramid                                      | F_HB700                     |
| 865 | (Partner) Boy 4                                       | N_EX650_BTL10               |
| 866 | (Partner) Girl 4                                      | N_EX670_BTL10               |
| 867 | (Partner) Guy 4                                       | N_EX680_BTL10               |
| 868 | (Partner) Woman 4                                     | N_EX690_BTL10               |
| 869 | (Player) Mickey (T-Stance)                            | P_EX210                     |
| 86A | (NPC) Chip                                            | WM_DC030                    |
| 86B | (NPC) Dale                                            | WM_DC040                    |
| 86C | (Enemy) Vivi (Struggle)                               | N_EX610_BTL                 |
|     | <ul><li>00 - Undefeatable                             |                             |
|     | <ul><li>01 - Struggle                                 |                             |
|     | <ul><li>02 - Clone                                    |                             |
| 86D | (RTN) Riku                                            | P_EH000_RTN                 |
| 86E | (Object) Yellow Crayon                                | F_TT650_10                  |
| 86F | (NPC) Terranort                                       | N_EX920                     |
| 870 | (Object) Letter                                       | F_HE810                     |
| 871 | (NPC) Hercules                                        | H_HE010_GOD                 |
| 872 | (RTN) Shrunken Head Pooh                              | N_PO010_SIT_RTN             |
| 873 | (RTN) Winnie the Pooh Book                            | F_HB650_RTN                 |
| 874 | (RTN) Honey Pot                                       | F_PO080_RTN                 |
| 875 | (Partner) Lock (Minigame)                             | N_NM050_BTL_TOY             |
| 874 | (Partner) Shock (Minigame)                            | N_NM060_BTL_TOY             |
| 877 | (Partner) Barrel (Minigame)                           | N_NM070_BTL_TOY             |
| 878 | (NPC) Sora (KH I) (Red)                               | P_EX120_NPC_RED             |
| 879 | (NPC) Sora (KH I) (Green)                             | P_EX120_NPC_GREEN           |
| 87A | (NPC) Sora (KH I) (Blue)                              | P_EX120_NPC_BLUE            |
| 87B | (Object) Trash Bag                                    | F_TT110_FREE                |
| 87C | (Object) Trash Bin                                    | F_TT100_FREE                |
| 87D | (Object) Cylinder Laser                               | F_EH080                     |
| 87F | (NPC) Hercules                                        | H_HE010_WEAK                |
| 880 | (Object) Bottle                                       | F_EX590                     |
| 881 | (Object) Letter                                       | F_EX600                     |
| 882 | (Shop) Moogle Shop                                    | SHOP_POINT_LOW              |
| 883 | (Prizebox) Present Box (Christmas Town)               | PRIZE_BOX_NM                |
| 884 | (Object) Cylinder Laser                               | F_EH070                     |
| 885 | (Object) Pete's Steamboat with Cornerstone            | F_WI380_RTN                 |
| 886 | (Object) Pete's Steamboat's Crane                     | F_WI390_RTN                 |
| 887 | (NPC) Ansem The Wise                                  | N_EX930                     |
| 888 | (Pause Dummy) Trick Ghost                             | M_EX500_GM                  |
| 889 | (Pause Dummy) Graveyard                               | M_EX790_GM                  |
| 88A | (Pause Dummy) Thresholder                             | B_BB100_GM                  |
| 88B | (Pause Dummy) Possessor                               | B_BB130_GM                  |
| 88C | (Pause Dummy) Shadow Stalker                          | B_BB120_GM                  |
| 88D | (Large Boss) Dragon Xemnas                            | B_EX330                     |
| 88E | (NPC) Roxas (Pajamas) (Attackable)                    | P_EX110_NPC_PAJAMAS         |
| 88F | (NPC) Sora                                            | WM_EX100                    |
| 890 | (NPC) Donald                                          | WM_EX020                    |
| 891 | (NPC) Goofy                                           | WM_EX030                    |
| 892 | (NPC) Sora (Sitting) (Attackable)                     | P_EX100_WM                  |
| 893 | (NPC) Donald (Sitting) (Attackable)                   | P_EX020_WM                  |
| 894 | (NPC) Goofy (Sitting) (Attackable)                    | P_EX030_WM                  |
| 895 | (NPC) Chip                                            | N_DC030_WM                  |
| 896 | (NPC) Dale                                            | N_DC040_WM                  |
| 897 | (Crowd) Cursed Medallions (Gamblers)                  | PRIZE_CA_GAMBLER            |
| 898 | (Crowd) Cursed Medallions (Grim Reaper II)            | PRIZE_CA_SEA                |
| 89A | (Enemy) Bomb Bell (Cylinder)                          | EH_G_EX250                  |
| 89B | (Party) Riku (Hovercraft)                             | P_EH000_SIDECAR             |
| 89C | (RTN) Hayner                                          | N_EX500_RAW_RTN             |
| 89D | (RTN) Pence                                           | N_EX510_RAW_RTN             |
| 89E | (RTN) Olette                                          | N_EX520_RAW_RTN             |
| 89F | (RTN) Vivi                                            | N_EX610_RAW_RTN             |
| 8A0 | (RTN) Seifer                                          | N_EX570_RAW_RTN             |
| 8A1 | (RTN) Setzer                                          | N_EX600_RAW_RTN             |
| 8A2 | (RTN) ???                                             | N_EX680_TT_PROTECT_RAW_RTN  |
| 8A3 | (RTN) ???                                             | N_EX680_TT_REFEREE_RAW_RTN  |
| 8A4 | (RTN) ???                                             | N_EX690_TT_ACCE_RAW_RTN     |
| 8A5 | (RTN) ???                                             | N_EX700_TT_WEAPON_RAW_RTN   |
| 8A6 | (RTN) ???                                             | N_EX710_TT_SWEETS_RAW_RTN   |
| 8A7 | (NPC) Roxas (Pajamas)                                 | H_EX510_PAJAMAS             |
| 8A8 | (NPC) Dusk                                            | H_EX990                     |
| 8A9 | (Object) Twilight Town Central Station Building       | F_TT880                     |
| 8AA | (RTN) Twilight Town Armor Shop Guy                    | N_EX680_TT_PRT_RAW_RTN      |
| 8AB | (RTN) Twilight Town Struggle Referee                  | N_EX680_TT_REF_RAW_RTN      |
| 8AC | (RTN) Twilight Town Accessory Shop Lady               | N_EX690_TT_ACC_RAW_RTN      |
| 8AD | (RTN) Twilight Town Weapon Shop Guy                   | N_EX700_TT_WPN_RAW_RTN      |
| 8AE | (RTN) Twilight Town Sweets Shop Lady                  | N_EX710_TT_SWT_RAW_RTN      |
| 8AF | (RTN) Yen Sid (Sitting)                               | N_TT010_SIT_RTN             |
| 8B0 | (Boss) Luxord's DM Cards (Invisible)                  | B_EX230                     |
| 8B2 | (Enemy) Platform                                      | B_EX350                     |
| 8B3 | (Object) ???                                          | F_EH110                     |
| 8B4 | (RTN) Twilight Town Struggle MC                       | N_EX700_TT_SPO_RAW_RTN      |
| 8B5 | (Boss) Axel I                                         | B_EX110_SKIRMISH            |
| 8B6 | (Boss) Sephiroth                                      | N_HB630                     |
| 8B7 | (Game Object) ???                                     | WM_CHECKER                  |
| 8B8 | (Pause Dummy) MCP                                     | F_TR580_GM                  |
| 8B9 | (RTN) Piglet                                          | N_PO030_AIR_RTN             |
| 8BB | (Treasure) Small Chest (Twilight Town)                | F_EX030_TT                  |
| 8BC | (Treasure) Large Chest (Twilight Town)                | F_EX040_TT                  |
| 8BD | (Object) Destiny's Embrace (Kairi's Keyblade)         | F_EH510                     |
| 8BE | (Large Enemy) Bolt Tower (Land of Dragons)            | M_EX800_MU                  |
| 8BF | (Large Enemy) Bolt Tower (Land of Dragons) Swarm      | M_EX800_MU_RAW              |
| 8C0 | (Game Object) Skateboard (Halloween Town)             | F_TT010_NM                  |
| 8C1 | (Game Object) Skateboard (Timeless River)             | F_TT010_WI                  |
| 8C2 | (Game Object) Skateboard (Agrabah)                    | F_TT010_AL                  |
| 8C3 | (Game Object) Skateboard (Olympus Coliseum)           | F_TT010_HE                  |
| 8C4 | (Game Object) Skateboard (Port Royal)                 | F_TT010_CA                  |
| 8C5 | (Game Object) Skateboard (Space Paranoids)            | F_TT010_TR                  |
| 8C6 | (Pause Dummy) Groundshaker                            | B_LK120_GM                  |
| 8C7 | (Enemy) Speeder                                       | EH_G_EX290                  |
| 8C8 | (Enemy) Spiked Roller                                 | EH_G_EX320                  |
| 8CB | (Crowd) ???                                           | M_EX990_E_CROWD             |
| 8CC | (Pause Dummy) Elizabeth                               | N_CA010_GM                  |
| 8CD | (Pause Dummy) Will                                    | N_CA020_GM                  |
| 8CE | (RTN) Dove (Targetable)                               | N_EX740_TT_SKATE_RTN        |
| 8CF | (NPC) 1000 Heartless Battlefront (T-Pose)             | N_HB520_TSURU_S             |
| 8D0 | (Enemy) Vivi                                          | N_EX610_BTL2                |
|     | <ul><li>00 - Undefeatable                             |                             |
|     | <ul><li>01 - Struggle                                 |                             |
|     | <ul><li>02 - Clone                                    |                             |
| 8D1 | (Party) Riku (Xemnas II)                              | P_EH000_LAST                |
| 8D2 | (Object) Dying Sora (Xemnas II)                       | P_EX100_LAST                |
| 8D4 | (NPC) Goofy (Space Paranoids)                         | P_EX030_TR_TSURU            |
| 8D5 | (Enemy) ???                                           | EH_G_EX120                  |
| 8D6 | (NPC) Ariel                                           | N_LM031_MATSU               |
| 8D7 | (NPC) Ariel                                           | H_LM031_MATSU               |
| 8D8 | (NPC) Stitch                                          | N_HB040_TSURU               |
| 8D9 | (Pause Dummy) Volcanic Lord                           | B_AL100_FIRE_GM             |
| 8DA | (Pause Dummy) Blizzard Lord                           | B_AL100_ICE_GM              |
| 8DB | (Pause Dummy) Grim Reaper                             | B_CA050_GM                  |
| 8DC | (Pause Dummy) Prison Keeper                           | B_NM100_GM                  |
| 8DD | (Pause Dummy) Storm Rider                             | B_MU120_GM                  |
| 8DE | (Pause Dummy) Xigbar                                  | B_EX140_GM                  |
| 8DF | (Pause Dummy) Saix                                    | B_EX160_GM                  |
| 8E0 | (Pause Dummy) Cerberus                                | B_HE020_GM                  |
| 8E1 | (Pause Dummy) Hades                                   | B_HE030_GM                  |
| 8E2 | (Pause Dummy) Hydra                                   | B_HE100_GM                  |
| 8E3 | (Pause Dummy) The Experiment                          | B_NM110_GM                  |
| 8E4 | (Pause Dummy) Jack Sparrow                            | P_CA000HUM_GM               |
| 8E5 | (Pause Dummy) Barbossa                                | B_CA010_HUM_GM              |
| 8E6 | (Pause Dummy) Xaldin                                  | B_EX130_GM                  |
| 8E7 | (Pause Dummy) Vexen                                   | N_CM040_GM                  |
| 8E8 | (Pause Dummy) Axel                                    | B_EX110_GM                  |
| 8E9 | (Pause Dummy) Demyx                                   | B_EX120_GM                  |
| 8EA | (Pause Dummy) Hercules                                | N_HE010_GM1                 |
| 8EB | (Pause Dummy) Hercules                                | N_HE010_GM2                 |
| 8EC | (Pause Dummy) Phil                                    | N_HE020_GM                  |
| 8ED | (Enemy) Bomb Bell (Dragon Xemnas)                     | EH_G_EX250_FLY              |
| 8EE | (Enemy) Luxord's Card (Attacking)                     | B_EX210_EH                  |
| 8EF | (Object) Ansem's Study Door                           | F_HB630_01                  |
| 8F0 | (Large Enemy) Bolt Tower (Disney Castle) Swarm        | M_EX800_DC                  |
| 8F1 | (Pause Dummy) Sephiroth                               | N_HB590_GM                  |
| 8F2 | (Boss) Leon (Buggy)                                   | N_HB530_BOSS                |
| 8F3 | (Boss) Cloud (Buggy)                                  | N_HB550_BOSS                |
| 8F4 | (Boss) Tifa (Buggy)                                   | N_HB570_BOSS                |
| 8F5 | (Boss) Yuffie (Buggy)                                 | N_HB580_BOSS                |
| 8F6 | (Enemy) Demyx's Water Clone                           | M_EX880_DANCER_EH           |
| 8F7 | (Boss) Demyx II (Boss)                                | B_EX120_HB                  |
|     | <ul><li>00 - Olympus Coliseum                         |                             |
|     | <ul><li>01 - Normal                                   |                             |
| 8F8 | (Boss) Leon                                           | N_HB530_BTL2                |
|     | <ul><li>01 - Pain & Panic Cup Round 10                |                             |
|     | <ul><li>02 - Pain & Panic Paradox Cup Round 10        |                             |
|     | <ul><li>03 - Hadex Paradox Cup Round 40               |                             |
|     | <ul><li>04 - Hades Paradox Cup Round 49               |                             |
| 8F9 | (Boss) Cloud                                          | N_HB550_BTL2                |
|     | <ul><li>01 - Hades Paradox Cup Round 25               |                             |
|     | <ul><li>02 - Hades Paradox Cup Round 40               |                             |
|     | <ul><li>03 - Hades Paradox Cup Round 49               |                             |
| 8FA | (Boss) Tifa                                           | N_HB570_BTL2                |
|     | <ul><li>01 - Hades Paradox Cup Round 10               |                             |
|     | <ul><li>02 - Hades Paradox Cup Round 25               |                             |
|     | <ul><li>03 - Hades Paradox Cup Round 49               |                             |
| 8FB | (Boss) Yuffie                                         | N_HB580_BTL2                |
|     | <ul><li>01 - Pain & Panic Cup Round 10                |                             |
|     | <ul><li>02 - Pain & Panic Paradox Cup Round 10        |                             |
|     | <ul><li>03 - Hadex Paradox Cup Round 10               |                             |
|     | <ul><li>04 - Hades Paradox Cup Round 49               |                             |
| 8FC | (Pause Dummy) MCP                                     | N_TR580_GM                  |
| 8FD | (RTN) Jack Sparrow                                    | P_CA000_KAJI_RTN            |
| 8FE | (RTN) Will Turner                                     | N_CA020_KAJI_RTN            |
| 900 | (RTN) Moogle                                          | N_EX640_SHOP_RTN            |
| 901 | (NPC) Maleficent (Halloween Town)                     | H_EX620_NM                  |
| 902 | (NPC) Maleficent (Halloween Town)                     | N_EX790_NM                  |
| 903 | (RTN) Girl with a Green Dress                         | N_EX670_TT_A_SKATE_RTN      |
| 904 | (NPC) Namine                                          | N_EX621                     |
| 905 | (RTN) Guy with a Green Pullover                       | N_EX680_TT_B_SKATE_RTN      |
| 906 | (RTN) Boy with a Green Shirt                          | N_EX650_TT_B_SKATE_RTN      |
| 907 | (Object) Cargo Climb Wagon                            | F_TT030_ETC                 |
| 908 | (RTN) Jack Sparrow                                    | P_CA000_KAJI_IS_RTN         |
| 909 | (RTN) Jack Sparrow                                    | P_CA000_KAJI_BP_RTN         |
| 90A | (RTN) Jack Sparrow (Undead)                           | P_CA000_KAJI_SKL_RTN        |
| 90B | (RTN) Donald                                          | P_EX020_NOBG_RTN            |
| 90C | (RTN) Goofy                                           | P_EX030_NOBG_RTN            |
| 90D | (RTN) Dusk (Closed Mouth)                             | M_EX990_ZIPPER_RTN          |
| 90E | (Boss) Hades (Cups?)                                  | B_HE030_CLSM                |
| 90F | (Boss) Pete (Cups?)                                   | N_EX760_BTL_CLSM            |
| 910 | (Boss) Hercules (Cups?)                               | N_HE010_BTL_CLSM            |
| 911 | (RTN) Cloud                                           | N_HB550_STAND_RTN           |
| 912 | (Boss) ??? (Targetable)                               | B_EX360                     |
| 913 | (RTN) Jack Sparrow's Compass                          | F_CA710_RTN                 |
| 914 | (RTN) Philoctetes                                     | N_HE020_MENU_RTN            |
| 915 | (RTN) Cogsworth                                       | N_BB050_SAD_RTN             |
| 916 | (RTN) Elizabeth                                       | N_CA010_SAD_RTN             |
| 917 | (RTN) Hayner                                          | N_EX500_ANGER_RTN           |
| 918 | (NPC) Xemnas II                                       | H_EX660_LAST                |
| 919 | (RTN) Raijin                                          | N_EX580_RAW_RTN             |
| 91A | (RTN) Fuujin                                          | N_EX590_RAW_RTN             |
| 91B | (Object) Giant Winnie the Pooh Book (Blank Cover)     | F_PO511                     |
| 91C | (Object) Giant Winnie the Pooh Book (Full Cover)      | F_PO512                     |
| 91D | (Object) Winnie the Pooh Book                         | F_HB650_01                  |
| 91E | (RTN) Hayner                                          | N_EX500_ANGER_RAW_RTN       |
| 91F | (Pause Dummy) Pumbaa                                  | N_LK020_GM                  |
| 920 | (Pause Dummy) Shan-Yu                                 | B_MU100_GM                  |
| 921 | (Pause Dummy) Hostile Program                         | B_TR000_GM                  |
| 922 | (RTN) Dusk (NPC)                                      | M_EX990_RTN_FIXCOLOR        |
| 923 | (Boss) Marluxia                                       | N_CM000_BTL                 |
|     | <ul><ul><li>00 - Absent Silhouette                    |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
| 924 | (NPC) Xemnas (Hooded)                                 | H_EX660_EV                  |
| 925 | (NPC) Organization XIII (Hooded)                      | N_EX840_EV                  |
| 926 | (Enemy) Mushroom I                                    | M_EX350_01                  |
| 927 | (Enemy) Mushroom II                                   | M_EX350_02                  |
| 928 | (Enemy) Mushroom III                                  | M_EX350_03                  |
| 929 | (Enemy) Mushroom IV                                   | M_EX350_04                  |
| 92A | (Enemy) Mushroom V                                    | M_EX350_05                  |
| 92B | (Enemy) Mushroom VI                                   | M_EX350_06                  |
| 92C | (Enemy) Mushroom VII                                  | M_EX350_07                  |
| 92D | (Enemy) Mushroom VIII                                 | M_EX350_08                  |
| 92E | (Enemy) Mushroom IX                                   | M_EX350_09                  |
| 92F | (Enemy) Mushroom X                                    | M_EX350_10                  |
| 930 | (Enemy) Mushroom XI                                   | M_EX350_11                  |
| 931 | (Enemy) Mushroom XII                                  | M_EX350_12                  |
| 932 | (Enemy) Mushroom XIII                                 | M_EX350_13                  |
|     | <ul><li>01 - Mushroom I                               |                             |
|     | <ul><li>02 - Mushroom II                              |                             |
|     | <ul><li>03 - Mushroom III                             |                             |
|     | <ul><li>04 - Mushroom IV                              |                             |
|     | <ul><li>05 - Mushroom V                               |                             |
|     | <ul><li>06 - Mushroom VI                              |                             |
|     | <ul><li>07 - Mushroom VII                             |                             |
|     | <ul><li>08 - Mushroom VIII                            |                             |
|     | <ul><li>09 - Mushroom IX                              |                             |
|     | <ul><li>0A - Mushroom X                               |                             |
|     | <ul><li>0B - Mushroom XI                              |                             |
|     | <ul><li>0C - Mushroom XII                             |                             |
| 933 | (Boss) Vexen                                          | N_CM040_BTL                 |
|     | <ul><ul><li>00 - Absent Silhouette                    |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
| 934 | (Enemy) Anti-Sora                                     | P_EX100_HTLF_BTL            |
|     | <ul><li>01 - Data 1                                   |                             |
|     | <ul><li>02 - Data 2                                   |                             |
|     | <ul><li>03 - Data 3                                   |                             |
|     | <ul><li>04 - Data 4                                   |                             |
|     | <ul><li>05 - Data 5                                   |                             |
| 935 | (Boss) Lexaeus                                        | N_CM020_BTL                 |
|     | <ul><ul><li>00 - Absent Silhouette                    |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
| 936 | (Boss) Roxas (Buggy)                                  | N_EX820_BTL                 |
| 937 | (Boss) Larxene (Buggy)                                | N_CM010_BTL                 |
| 938 | (Boss) Zexion (Buggy)                                 | N_CM030_BTL                 |
| 939 | (Weapon) Two Become One                               | W_EX010_P0                  |
| 93A | (Weapon) Winner's Proof                               | W_EX010_R0                  |
| 93B | (Weapon) Two Become One (Halloween Town)              | W_EX010_P0_NM               |
| 93C | (Weapon) Winner's Proof (Halloween Town)              | W_EX010_R0_NM               |
| 93D | (Weapon) Two Become One (Space Paranoids)             | W_EX010_P0_TR               |
| 93E | (Weapon) Winner's Proof (Space Paranoids)             | W_EX010_R0_TR               |
| 93F | (Weapon) Two Become One (Timeless River)              | W_EX010_P0_WI               |
| 940 | (Weapon) Winner's Proof (Timeless River)              | W_EX010_R0_WI               |
| 941 | (Weapon) Centurion                                    | W_EX020_B0                  |
| 942 | (Weapon) Plain Mushroom                               | W_EX020_C0                  |
| 943 | (Weapon) Centurion (Halloween Town)                   | W_EX020_B0_NM               |
| 944 | (Weapon) Plain Mushroom (Halloween Town)              | W_EX020_C0_NM               |
| 945 | (Weapon) Centurion (Space Paranoids)                  | W_EX020_B0_TR               |
| 946 | (Weapon) Plain Mushroom (Space Paranoids)             | W_EX020_C0_TR               |
| 947 | (Weapon) Centurion (Timeless River)                   | W_EX020_B0_WI               |
| 948 | (Weapon) Plain Mushroom (Timeless River)              | W_EX020_C0_WI               |
| 949 | (Weapon) Frozen Pride                                 | W_EX030_B0                  |
| 94A | (Weapon) Joyous Mushroom                              | W_EX030_C0                  |
| 94B | (Weapon) Frozen Pride (Halloween Town)                | W_EX030_B0_NM               |
| 94C | (Weapon) Joyous Mushroom (Halloween Town)             | W_EX030_C0_NM               |
| 94D | (Weapon) Frozen Pride (Space Paranoids)               | W_EX030_B0_TR               |
| 94E | (Weapon) Joyous Mushroom (Space Paranoids)            | W_EX030_C0_TR               |
| 94F | (Weapon) Frozen Pride (Timeless River)                | W_EX030_B0_WI               |
| 950 | (Weapon) Joyous Mushroom (Timeless River)             | W_EX030_C0_WI               |
| 951 | (Boss) Roxas                                          | B_EX390                     |
|     | <ul><ul><li>00 - Normal                               |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
| 952 | (Game Object) ???                                     | W_EX010_ROXAS_LIGHT         |
| 953 | (Game Object) ???                                     | W_EX010_ROXAS_DARK          |
| 954 | (Game Object) Whirlwind                               | F_HB090                     |
| 955 | (Player) Sora (Christmas Town)                        | P_EX100_XM                  |
| 956 | (Player) Sora (Valor Form) (Christmas Town)           | P_EX100_XM_BTLF             |
| 957 | (Player) Sora (Wisdom Form) (Christmas Town)          | P_EX100_XM_MAGF             |
| 958 | (Player) Sora (Master Form) (Christmas Town)          | P_EX100_XM_TRIF             |
| 959 | (Player) Sora (Final Form) (Christmas Town)           | P_EX100_XM_ULTF             |
| 95A | (Player) Sora (Anti Form) (Christmas Town)            | P_EX100_XM_HTLF             |
| 95B | (Party) Donald (Christmas Town)                       | P_EX020_XM                  |
| 95C | (Party) Goofy (Christmas Town)                        | P_EX030_XM                  |
| 95D | (Player) Sora (Limit Form)                            | P_EX100_KH1F                |
| 95E | (Player) Sora (Limit Form) (Halloween Town)           | P_EX100_NM_KH1F             |
| 95F | (Player) Sora (Limit Form) (Christmas Town)           | P_EX100_XM_KH1F             |
| 960 | (Player) Sora (Limit Form) (Space Paranoids)          | P_EX100_TR_KH1F             |
| 961 | (Player) Sora (Limit Form) (Timeless River)           | P_EX100_WI_KH1F             |
| 962 | (Boss) Larxene                                        | B_EX400                     |
|     | <ul><li>00 - Normal                                   |                             |
|     | <ul><ul><li>00 - Absent Silhouette                    |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
|     | <ul><li>01 - Invisible Clone                          |                             |
| 963 | (Enemy) Magic Phantom                                 | M_EX500_HB                  |
| 964 | (Enemy) Beffudler                                     | M_EX520_HB                  |
| 965 | (Enemy) Iron Hammer                                   | M_EX560_HB                  |
| 966 | (Large Enemy) Mad Ride                                | M_EX640_HB                  |
| 967 | (Enemy) Camo Cannon                                   | M_EX650_HB                  |
| 968 | (Large Enemy) Reckless                                | M_EX680_HB                  |
| 969 | (Enemy) Lance Warrior                                 | M_EX690_HB                  |
| 96A | (Enemy) Aerial Champ                                  | M_EX780_HB                  |
| 96B | (Enemy) Necromancer                                   | M_EX720_HB                  |
| 96C | (Enemy) Spring Metal                                  | M_EX120_HB                  |
| 96D | (Enemy) Aerial Viking                                 | M_EX210_HB                  |
| 96E | (Enemy) Runemaster                                    | M_EX530_HB                  |
| 96F | (Boss) Terra/Lingering Will                           | B_EX420                     |
| 970 | (Game Object) Cavern of Remembrance Horizontal Pillar | F_HB050                     |
| 971 | (Game Object) Cavern of Remembrance Vertical Pillar   | F_HB060                     |
| 972 | (Game Object) Vexen's Absent Silhouette Portal        | F_EX210                     |
| 973 | (Game Object) Lexaeus' Absent Silhouette Portal       | F_EX220                     |
| 974 | (Game Object) Zexion's Absent Silhouette Portal       | F_EX230                     |
| 975 | (Game Object) Marluxia's Absent Silhouette Portal     | F_EX240                     |
| 976 | (Game Object) Larxene's Absent Silhouette Portal      | F_EX250                     |
| 977 | (NPC) Ansem with Heartless Guardian                   | N_ZZ160_EV                  |
| 978 | (Object) Cavern of Remembrance Spiral Pillar          | F_HB740                     |
| 979 | (Object) Cavern of Remembrance Horizontal Pillar      | F_HB750                     |
| 97A | (Object) Cave of Remembrance Vertical Pillar          | F_HB760                     |
| 97B | (Boss) Zexion                                         | B_EX370                     |
|     | <ul><ul><li>00 - Absent Silhouette                    |                             |
|     | <ul><ul><li>01 - Data                                 |                             |
| 97C | (Pause Dummy) Magic Phantom                           | M_EX500_HB_GM               |
| 97D | (Enemy) Zexion's Book                                 | B_EX380                     |
| 97E | (Enemy) ???                                           | B_EX410                     |
| 97F | (Player) Sora (Limit Form)                            | H_EX500_KH1F                |
| 980 | (Player) Sora (Limit Form) (Halloween Town)           | H_EX500_NM_KH1F             |
| 981 | (Player) Sora (Christmas Town)                        | H_EX500_XM                  |
| 982 | (Player) Sora (Valor Form) (Christmas Town)           | H_EX500_XM_BTLF             |
| 983 | (Player) Sora (Wisdom Form) (Christmas Town)          | H_EX500_XM_MAGF             |
| 984 | (Player) Sora (Master Form) (Christmas Town)          | H_EX500_XM_TRIF             |
| 985 | (Player) Sora (Final Form) (Christmas Town)           | H_EX500_XM_ULTF             |
| 986 | (Player) Sora (Limit Form) (Christmas Town)           | H_EX500_XM_KH1F             |
| 987 | (Player) Sora (Limit Form) (Space Paranoids)          | H_EX500_TR_KH1F             |
| 988 | (Jigsaw) Puzzle Crown                                 | F_EX260                     |
| 989 | (Weapon) Save The Queen+                              | W_EX020_A4                  |
| 98A | (Weapon) Centurion+                                   | W_EX020_B4                  |
| 98B | (Weapon) Plain Mushroom+                              | W_EX020_C4                  |
| 98C | (Weapon) Precious Mushroom                            | W_EX020_C8                  |
| 98D | (Weapon) Precious Mushroom+                           | W_EX020_CC                  |
| 98E | (Weapon) Premium Mushroom                             | W_EX020_CG                  |
| 98F | (Weapon) Save The Queen+ (Halloween Town)             | W_EX020_A4_NM               |
| 990 | (Weapon) Centurion+ (Halloween Town)                  | W_EX020_B4_NM               |
| 991 | (Weapon) Plain Mushroom+ (Halloween Town)             | W_EX020_C4_NM               |
| 992 | (Weapon) Precious Mushroom (Halloween Town)           | W_EX020_C8_NM               |
| 993 | (Weapon) Precious Mushroom+ (Halloween Town)          | W_EX020_CC_NM               |
| 994 | (Weapon) Premium Mushroom (Halloween Town)            | W_EX020_CG_NM               |
| 995 | (Weapon) Save The Queen+ (Space Paranoids)            | W_EX020_A4_TR               |
| 996 | (Weapon) Centurion+ (Space Paranoids)                 | W_EX020_B4_TR               |
| 997 | (Weapon) Plain Mushroom+ (Space Paranoids)            | W_EX020_C4_TR               |
| 998 | (Weapon) Precious Mushroom (Space Paranoids)          | W_EX020_C8_TR               |
| 999 | (Weapon) Precious Mushroom+ (Space Paranoids)         | W_EX020_CC_TR               |
| 99A | (Weapon) Premium Mushroom (Space Paranoids)           | W_EX020_CG_TR               |
| 99B | (Weapon) Save The Queen+ (Timeless River)             | W_EX020_A4_WI               |
| 99C | (Weapon) Centurion+ (Timeless River)                  | W_EX020_B4_WI               |
| 99D | (Weapon) Plain Mushroom+ (Timeless River)             | W_EX020_C4_WI               |
| 99E | (Weapon) Precious Mushroom (Timeless River)           | W_EX020_C8_WI               |
| 99F | (Weapon) Precious Mushroom+ (Timeless River)          | W_EX020_CC_WI               |
| 9A0 | (Weapon) Premium Mushroom (Timeless River)            | W_EX020_CG_WI               |
| 9A1 | (Weapon) Save the King+                               | W_EX030_A4                  |
| 9A2 | (Weapon) Frozen Pride+                                | W_EX030_B4                  |
| 9A3 | (Weapon) Joyous Mushroom+                             | W_EX030_C4                  |
| 9A4 | (Weapon) Majestic Mushroom                            | W_EX030_C8                  |
| 9A5 | (Weapon) Majestic Mushroom+                           | W_EX030_CC                  |
| 9A6 | (Weapon) Ultimate Mushroom                            | W_EX030_CG                  |
| 9A7 | (Weapon) Save the King+ (Halloween Town)              | W_EX030_A4_NM               |
| 9A8 | (Weapon) Frozen Pride+ (Halloween Town)               | W_EX030_B4_NM               |
| 9A9 | (Weapon) Joyous Mushroom+ (Halloween Town)            | W_EX030_C4_NM               |
| 9AA | (Weapon) Majestic Mushroom (Halloween Town)           | W_EX030_C8_NM               |
| 9AB | (Weapon) Majestic Mushroom+ (Halloween Town)          | W_EX030_CC_NM               |
| 9AC | (Weapon) Ultimate Mushroom (Halloween Town)           | W_EX030_CG_NM               |
| 9AD | (Weapon) Save the King+ (Space Paranoids)             | W_EX030_A4_TR               |
| 9AE | (Weapon) Frozen Pride+ (Space Paranoids)              | W_EX030_B4_TR               |
| 9AF | (Weapon) Joyous Mushroom+ (Space Paranoids)           | W_EX030_C4_TR               |
| 9B0 | (Weapon) Majestic Mushroom (Space Paranoids)          | W_EX030_C8_TR               |
| 9B1 | (Weapon) Majestic Mushroom+ (Space Paranoids)         | W_EX030_CC_TR               |
| 9B2 | (Weapon) Ultimate Mushroom (Space Paranoids)          | W_EX030_CG_TR               |
| 9B3 | (Weapon) Save the King+ (Timeless River)              | W_EX030_A4_WI               |
| 9B4 | (Weapon) Frozen Pride+ (Timeless River)               | W_EX030_B4_WI               |
| 9B5 | (Weapon) Joyous Mushroom+ (Timeless River)            | W_EX030_C4_WI               |
| 9B6 | (Weapon) Majestic Mushroom (Timeless River)           | W_EX030_C8_WI               |
| 9B7 | (Weapon) Majestic Mushroom+ (Timeless River)          | W_EX030_CC_WI               |
| 9B8 | (Weapon) Ultimate Mushroom (Timeless River)           | W_EX030_CG_WI               |
| 9B9 | (Game Object) Cavern of Remembrance Large Brown Block | F_HB140                     |
| 9BA | (Object) Cavern of Remembrance Orb (Red)              | F_HB040                     |
| 9BB | (Game Object) Cavern of Remembrance Small Brown Block | F_HB050_23                  |
| 9BC | (Object) Cavern of Remembrance Orb (Blue)             | F_HB040_BL                  |
| 9BD | (Object) Cavern of Remembrance Orb (Yellow)           | F_HB040_YE                  |
| 9BE | (Object) Cavern of Remembrance Orb (White)            | F_HB040_WH                  |
| 9BF | (Game Object) Cavern of Remembrance Stalactite        | F_HB070                     |
| 9C0 | (Game Object) Cavern of Remembrance Steam Wheel       | F_HB080                     |
| 9C1 | (Game Object) ???                                     | F_HB110                     |
| 9C2 | (Game Object) ???  (Targetable)                       | F_HB120                     |
| 9C3 | (Game Object) Data Portal                             | F_HB130                     |
| 9C4 | (Boss) Axel (Data)                                    | B_EX110_LV99                |
| 9C5 | (Boss) Xigbar (Data)                                  | B_EX140_LV99                |
| 9C6 | (Boss) Saix (Data)                                    | B_EX160_LV99                |
| 9C7 | (Game Object) ???                                     | F_HB100                     |
| 9C8 | (Boss) Luxord (Data)                                  | B_EX150_LV99                |
| 9C9 | (Boss) Xemnas I (Data)                                | B_EX170_LV99                |
| 9CA | (Boss) Xemnas II (Data)                               | B_EX170_LAST_LV99           |
|     | <ul><li>00 - Invisible Clone                          |                             |
|     | <ul><li>01 - Normal                                   |                             |
| 9CB | (Boss) Xaldin (Data)                                  | B_EX130_LV99                |
| 9CC | (Boss) Demyx (Data)                                   | B_EX120_HB_LV99             |
| 9CD | (Enemy) Bulky Vendor (Halloween Town)                 | M_EX590_NM                  |
| 9CE | (Object) Door to Underground Facility 2               | F_HB730                     |
| 9CF | (Weapon) Frozen Pride (Pride Lands)                   | W_EX030_B0_LK               |
| 9D0 | (Weapon) Frozen Pride+ (Pride Lands)                  | W_EX030_B4_LK               |
| 9D1 | (Crowd) Prize from Mushroom III                       | PRIZE_M_EX350_03            |
| 9E5 | (Object) Floor Concealing Underground Facility        | F_HB710                     |
| 9E6 | (Object) Door to Underground Facility 1               | F_HB720                     |
| 9E7 | (NPC) Aqua's Armor                                    | N_EX970                     |
| 9E8 | (Object) Data Xaldin's Portal                         | F_HB770                     |
| 9E9 | (Object) Data Axel's Portal                           | F_HB780                     |
| 9EA | (Object) Data Demyx's Portal                          | F_HB790                     |
| 9EB | (Enemy) Mushroom VI                                   | M_EX350_06_SU               |
| 9EC | (Treasure) Large Chest (Cavern of Remembrance)        | F_EX040_HB                  |
| 9ED | (RTN) Donald (Christmas Town)                         | P_EX020_XM_RTN              |
| 9EE | (RTN) Goofy (Christmas Town)                          | P_EX030_XM_RTN              |
| 9EF | (RTN) ???                                             | N_EX700_TT_SPO_RAW_TALK_RTN |
| 9F0 | (RTN) ???                                             | N_EX700_TT_SPO_RAW2_RTN     |
| 9F1 | (RTN) ???                                             | N_EX700_TT_SPO_RW2_RTN      |
| 9F2 | (Weapon) Shaman's Relic+                              | W_EX020_94                  |
| 9F3 | (Weapon) Shaman's Relic+ (Halloween Town)             | W_EX020_94_NM               |
| 9F4 | (Weapon) Shaman's Relic+ (Space Paranoids)            | W_EX020_94_TR               |
| 9F5 | (Weapon) Shaman's Relic+ (Timeless River)             | W_EX020_94_WI               |
| 9F6 | (Weapon) Akashic Record+                              | W_EX030_84                  |
| 9F7 | (Weapon) Akashic Record+ (Halloween Town)             | W_EX030_84_NM               |
| 9F8 | (Weapon) Akashic Record+ (Space Paranoids)            | W_EX030_84_TR               |
| 9F9 | (Weapon) Akashic Record+ (Timeless River)             | W_EX030_84_WI               |
| 9FA | (Enemy) Demyx's Water Clone (Data)                    | M_EX880_DANCER_LV99         |
| 9FB | (Object) Portal to Keyblade Graveyard                 | F_EX000_DC                  |
| 9FC | (Enemy) Saix's Claymore (Data)                        | B_EX220_LV99                |
| 9FD | (Enemy Object) Lingering Will's Ultima Cannon Shot    | B_EX430                     |
| 9FE | (Pause Dummy) Mushroom II                             | M_EX350_02_GM               |
| 9FF | (Pause Dummy) Mushroom XI                             | M_EX350_11_GM               |
| A00 | (Object) Xemnas' CD                                   | F_HB601                     |
| A01 | (NPC) Zexion                                          | H_CM030                     |