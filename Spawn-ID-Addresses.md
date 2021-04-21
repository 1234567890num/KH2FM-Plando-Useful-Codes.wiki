These are the addresses that saves the MAP, BTL, and EVT IDs. These are the values that will be used the next time you go into the room. These are also the values used as conditionals for GoA mod.

These values are updated when an event happens and the corresponding [story flag](https://github.com/1234567890num/KH2FM-Plando-Useful-Codes/wiki/Progress-Flags) is off. Hard to understand, but can be powerful if you do. ~~You can even force people to do Day 5 of STT or HB before SP2~~

| Offset | Type  | Content    |
|:------:|-------|------------|
| 0      | Int   | MAP Loaded |
| 2      | Byte  | BTL Loaded |
| 4      | Byte  | EVT Loaded |

| World ID | Room ID | Address | Room                                                       | World                    |
|:--------:|:-------:|---------|------------------------------------------------------------|--------------------------|
|    01    |    00   | 032BCC0 | The Dark Margin                                            | World of Darkness        |
|    01    |    01   | 032BCC6 | Loop Demo                                                  | World of Darkness        |
|    02    |    00   | 032BE40 | The Empty Realm                                            | Twilight Town            |
|    02    |    01   | 032BE46 | Roxas' Room                                                | Twilight Town            |
|    02    |    02   | 032BE4C | The Usual Spot                                             | Twilight Town            |
|    02    |    03   | 032BE52 | Back Alley                                                 | Twilight Town            |
|    02    |    04   | 032BE58 | Sandlot                                                    | Twilight Town            |
|    02    |    05   | 032BE5E | Sandlot (Day 4)                                            | Twilight Town            |
|    02    |    06   | 032BE64 | Market Street: Station Heights                             | Twilight Town            |
|    02    |    07   | 032BE6A | Market Street: Tram Common                                 | Twilight Town            |
|    02    |    08   | 032BE70 | Station Plaza                                              | Twilight Town            |
|    02    |    09   | 032BE76 | Central Station                                            | Twilight Town            |
|    02    |    0A   | 032BE7C | Sunset Terrace                                             | Twilight Town            |
|    02    |    0B   | 032BE82 | Sunset Station                                             | Twilight Town            |
|    02    |    0C   | 032BE88 | Sunset Hill                                                | Twilight Town            |
|    02    |    0D   | 032BE8E | The Woods                                                  | Twilight Town            |
|    02    |    0E   | 032BE94 | The Old Mansion                                            | Twilight Town            |
|    02    |    0F   | 032BE9A | Mansion: Foyer                                             | Twilight Town            |
|    02    |    10   | 032BEA0 | Mansion: Dining Room                                       | Twilight Town            |
|    02    |    11   | 032BEA6 | Mansion: Library                                           | Twilight Town            |
|    02    |    12   | 032BEAC | Mansion: The White Room                                    | Twilight Town            |
|    02    |    13   | 032BEB2 | Mansion: Basement Hall                                     | Twilight Town            |
|    02    |    14   | 032BEB8 | Mansion: Basement Hall (Axel II)                           | Twilight Town            |
|    02    |    15   | 032BEBE | Mansion: Computer Room                                     | Twilight Town            |
|    02    |    16   | 032BEC4 | Mansion: Basement Corridor                                 | Twilight Town            |
|    02    |    17   | 032BECA | Mansion: Pod Room                                          | Twilight Town            |
|    02    |    18   | 032BED0 | On the Train                                               | Twilight Town            |
|    02    |    19   | 032BED6 | The Tower                                                  | Twilight Town            |
|    02    |    1A   | 032BEDC | Tower: Entryway                                            | Twilight Town            |
|    02    |    1B   | 032BEE2 | Tower: Sorcerer´s Loft                                     | Twilight Town            |
|    02    |    1C   | 032BEE8 | Tower: Wardrobe                                            | Twilight Town            |
|    02    |    1D   | 032BEEE | Tower: Star Chamber                                        | Twilight Town            |
|    02    |    1E   | 032BEF4 | Tower: Moon Chamber                                        | Twilight Town            |
|    02    |    1F   | 032BEFA | Tower: Wayward Stairs (Lower Level)                        | Twilight Town            |
|    02    |    20   | 032BF00 | Station of Serenity                                        | Twilight Town            |
|    02    |    21   | 032BF06 | Station of Calling                                         | Twilight Town            |
|    02    |    22   | 032BF0C | Station of Awakening (Twilight Thorn)                      | Twilight Town            |
|    02    |    23   | 032BF12 | The Mysterial Train                                        | Twilight Town            |
|    02    |    24   | 032BF18 | Tunnelway                                                  | Twilight Town            |
|    02    |    25   | 032BF1E | Underground Concourse                                      | Twilight Town            |
|    02    |    26   | 032BF24 | Tower: Wayward Stairs (Middle Level)                       | Twilight Town            |
|    02    |    27   | 032BF2A | Tower: Wayward Stairs (Upper Level)                        | Twilight Town            |
|    02    |    28   | 032BF30 | Betwixt and Between                                        | Twilight Town            |
|    02    |    29   | 032BF36 | The Old Mansion (with Barriers)                            | Twilight Town            |
|    03    |    00   | 032BFC0 | Beach                                                      | Destiny Island           |
|    03    |    01   | 032BFC6 | Main Island: Ocean's Road                                  | Destiny Island           |
|    03    |    02   | 032BFCC | Main Island: Shore                                         | Destiny Island           |
|    04    |    00   | 032C140 | Villain's Vale                                             | Hollow Bastion           |
|    04    |    01   | 032C146 | The Dark Depths                                            | Hollow Bastion           |
|    04    |    02   | 032C14C | The Great Maw                                              | Hollow Bastion           |
|    04    |    03   | 032C152 | Crystal Fissure                                            | Hollow Bastion           |
|    04    |    04   | 032C158 | Castle Gate                                                | Hollow Bastion           |
|    04    |    05   | 032C15E | Ansem´s Study                                              | Hollow Bastion           |
|    04    |    06   | 032C164 | Postern                                                    | Hollow Bastion           |
|    04    |    07   | 032C16A | Restoration Site (Intact)                                  | Hollow Bastion           |
|    04    |    08   | 032C170 | Bailey (Intact)                                            | Hollow Bastion           |
|    04    |    09   | 032C176 | Borough                                                    | Hollow Bastion           |
|    04    |    0A   | 032C17C | Marketplace                                                | Hollow Bastion           |
|    04    |    0B   | 032C182 | Corridors                                                  | Hollow Bastion           |
|    04    |    0C   | 032C188 | Heartless Manufactory                                      | Hollow Bastion           |
|    04    |    0D   | 032C18E | Merlin´s House                                             | Hollow Bastion           |
|    04    |    0E   | 032C194 | Castle Oblivion                                            | Hollow Bastion           |
|    04    |    0F   | 032C19A | Ansem´s Study                                              | Hollow Bastion           |
|    04    |    10   | 032C1A0 | Ravine Trail                                               | Hollow Bastion           |
|    04    |    11   | 032C1A6 | The Great Maw                                              | Hollow Bastion           |
|    04    |    12   | 032C1AC | Restoration Site (Destroyed)                               | Hollow Bastion           |
|    04    |    13   | 032C1B2 | Bailey (Destroyed)                                         | Hollow Bastion           |
|    04    |    14   | 032C1B8 | Corridors (with Barriers)                                  | Hollow Bastion           |
|    04    |    15   | 032C1BE | Cavern of Remembrance: Depths                              | Hollow Bastion           |
|    04    |    16   | 032C1C4 | Cavern of Remembrance: Mining Area                         | Hollow Bastion           |
|    04    |    17   | 032C1CA | Cavern of Remembrance: Engine Chamber                      | Hollow Bastion           |
|    04    |    18   | 032C1D0 | Cavern of Remembrance: Mineshaft                           | Hollow Bastion           |
|    04    |    19   | 032C1D6 | Transport to Remembrance                                   | Hollow Bastion           |
|    04    |    1A   | 032C1DC | Garden of Assemblage                                       | Hollow Bastion           |
|    04    |    1B   | 032C1E2 | Underground Facility                                       | Hollow Bastion           |
|    04    |    20   | 032C200 | The Old Mansion                                            | Hollow Bastion           |
|    04    |    21   | 032C206 | Station of Remembrance                                     | Hollow Bastion           |
|    04    |    22   | 032C20C | Destiny Island                                             | Hollow Bastion           |
|    04    |    26   | 032C224 | Station of Oblivion                                        | Hollow Bastion           |
|    05    |    00   | 032C2C0 | Entrance Hall                                              | Beast's Castle           |
|    05    |    01   | 032C2C6 | Parlor                                                     | Beast's Castle           |
|    05    |    02   | 032C2CC | Belle´s Room                                               | Beast's Castle           |
|    05    |    03   | 032C2D2 | The Beast´s Room                                           | Beast's Castle           |
|    05    |    04   | 032C2D8 | Ballroom (Light)                                           | Beast's Castle           |
|    05    |    05   | 032C2DE | Ballroom (Dark)                                            | Beast's Castle           |
|    05    |    06   | 032C2E4 | Courtyard                                                  | Beast's Castle           |
|    05    |    07   | 032C2EA | The East Wing                                              | Beast's Castle           |
|    05    |    08   | 032C2F0 | The West Hall                                              | Beast's Castle           |
|    05    |    09   | 032C2F6 | The West Wing                                              | Beast's Castle           |
|    05    |    0A   | 032C2FC | Dungeon                                                    | Beast's Castle           |
|    05    |    0B   | 032C302 | Undercroft                                                 | Beast's Castle           |
|    05    |    0C   | 032C308 | Secret Passage                                             | Beast's Castle           |
|    05    |    0D   | 032C30E | Bridge                                                     | Beast's Castle           |
|    05    |    0E   | 032C314 | Ballroom                                                   | Beast's Castle           |
|    05    |    0F   | 032C31A | Bridge (Xaldin)                                            | Beast's Castle           |
|    06    |    00   | 032C440 | The Coliseum                                               | Olympus Coliseum         |
|    06    |    01   | 032C446 | Coliseum Gates (Intact)                                    | Olympus Coliseum         |
|    06    |    02   | 032C44C | Coliseum Gates (Destroyed) (Day)                           | Olympus Coliseum         |
|    06    |    03   | 032C452 | Underworld Entrance                                        | Olympus Coliseum         |
|    06    |    04   | 032C458 | Coliseum Foyer                                             | Olympus Coliseum         |
|    06    |    05   | 032C45E | Valley of the Dead                                         | Olympus Coliseum         |
|    06    |    06   | 032C464 | Hades´ Chamber                                             | Olympus Coliseum         |
|    06    |    07   | 032C46A | Cave of the Dead: Entrance                                 | Olympus Coliseum         |
|    06    |    08   | 032C470 | Well of Captivity                                          | Olympus Coliseum         |
|    06    |    09   | 032C476 | The Underdrome                                             | Olympus Coliseum         |
|    06    |    0A   | 032C47C | Cave of the Dead: Inner Chamber                            | Olympus Coliseum         |
|    06    |    0B   | 032C482 | Underworld Caverns: Entrance                               | Olympus Coliseum         |
|    06    |    0C   | 032C488 | The Lock                                                   | Olympus Coliseum         |
|    06    |    0D   | 032C48E | The Underdrome                                             | Olympus Coliseum         |
|    06    |    0E   | 032C494 | Coliseum Gates (Destroyed) (Night)                         | Olympus Coliseum         |
|    06    |    0F   | 032C49A | Cave of the Dead: Passage                                  | Olympus Coliseum         |
|    06    |    10   | 032C4A0 | Underworld Caverns: The Lost Road                          | Olympus Coliseum         |
|    06    |    11   | 032C4A6 | Underworld Caverns: Atrium                                 | Olympus Coliseum         |
|    06    |    12   | 032C4AC | Coliseum Gates (Hydra)                                     | Olympus Coliseum         |
|    06    |    13   | 032C4B2 | The Underdrome (Hades)                                     | Olympus Coliseum         |
|    07    |    00   | 032C5C0 | Agrabah                                                    | Agrabah                  |
|    07    |    01   | 032C5C6 | Bazaar                                                     | Agrabah                  |
|    07    |    02   | 032C5CC | The Peddler´s Shop (Poor)                                  | Agrabah                  |
|    07    |    03   | 032C5D2 | The Palace                                                 | Agrabah                  |
|    07    |    04   | 032C5D8 | Vault                                                      | Agrabah                  |
|    07    |    05   | 032C5DE | Above Agrabah                                              | Agrabah                  |
|    07    |    06   | 032C5E4 | Palace Walls                                               | Agrabah                  |
|    07    |    07   | 032C5EA | The Cave of Wonders: Entrance                              | Agrabah                  |
|    07    |    09   | 032C5F0 | The Cave of Wonders: Stone Guardians                       | Agrabah                  |
|    07    |    0A   | 032C5F6 | The Cave of Wonders: Treasure Room                         | Agrabah                  |
|    07    |    0B   | 032C5FC | Ruined Chamber                                             | Agrabah                  |
|    07    |    0C   | 032C602 | The Cave of Wonders: Valley of Stone                       | Agrabah                  |
|    07    |    0D   | 032C608 | The Cave of Wonders: Chasm of Challenges                   | Agrabah                  |
|    07    |    0E   | 032C60E | Sandswept Ruins                                            | Agrabah                  |
|    07    |    0F   | 032C614 | The Peddler´s Shop (Rich)                                  | Agrabah                  |
|    08    |    00   | 032C740 | Bamboo Grove                                               | Land of Dragons          |
|    08    |    01   | 032C746 | Encampment                                                 | Land of Dragons          |
|    08    |    02   | 032C74C | Checkpoint                                                 | Land of Dragons          |
|    08    |    03   | 032C752 | Mountain Trail                                             | Land of Dragons          |
|    08    |    04   | 032C758 | Village                                                    | Land of Dragons          |
|    08    |    05   | 032C75E | Village Cave                                               | Land of Dragons          |
|    08    |    06   | 032C764 | Ridge                                                      | Land of Dragons          |
|    08    |    07   | 032C76A | Summit                                                     | Land of Dragons          |
|    08    |    08   | 032C770 | Imperial Square                                            | Land of Dragons          |
|    08    |    09   | 032C776 | Palace Gate                                                | Land of Dragons          |
|    08    |    0A   | 032C77C | Antechamber                                                | Land of Dragons          |
|    08    |    0B   | 032C782 | Throne Room                                                | Land of Dragons          |
|    08    |    0C   | 032C788 | Village                                                    | Land of Dragons          |
|    09    |    00   | 032C8C0 | The Hundred Acre Wood                                      | 100 Acre Wood            |
|    09    |    01   | 032C8C6 | Starry Hill                                                | 100 Acre Wood            |
|    09    |    02   | 032C8CC | Pooh Bear´s House                                          | 100 Acre Wood            |
|    09    |    03   | 032C8D2 | Rabbit´s House                                             | 100 Acre Wood            |
|    09    |    04   | 032C8D8 | Piglet´s House                                             | 100 Acre Wood            |
|    09    |    05   | 032C8DE | Kanga´s House                                              | 100 Acre Wood            |
|    09    |    06   | 032C8E4 | A Windsday Tale                                            | 100 Acre Wood            |
|    09    |    07   | 032C8EA | The Honey Hunt                                             | 100 Acre Wood            |
|    09    |    08   | 032C8F0 | Blossom Valley                                             | 100 Acre Wood            |
|    09    |    09   | 032C8F6 | The Spooky Cave                                            | 100 Acre Wood            |
|    0A    |    01   | 032CA40 | Pride Rock                                                 | Pride Lands              |
|    0A    |    02   | 032CA46 | Stone Hollow                                               | Pride Lands              |
|    0A    |    03   | 032CA4C | The King's Den                                             | Pride Lands              |
|    0A    |    04   | 032CA52 | Wildebeest Valley (Present)                                | Pride Lands              |
|    0A    |    05   | 032CA58 | The Savannah                                               | Pride Lands              |
|    0A    |    06   | 032CA5E | Elephant Graveyard                                         | Pride Lands              |
|    0A    |    07   | 032CA64 | Gorge                                                      | Pride Lands              |
|    0A    |    08   | 032CA6A | Jungle                                                     | Pride Lands              |
|    0A    |    09   | 032CA70 | Oasis (Day)                                                | Pride Lands              |
|    0A    |    0A   | 032CA76 | Pride Rock (Lush)                                          | Pride Lands              |
|    0A    |    0B   | 032CA7C | Oasis (Night)                                              | Pride Lands              |
|    0A    |    0C   | 032CA82 | Overlook                                                   | Pride Lands              |
|    0A    |    0D   | 032CA88 | Peak                                                       | Pride Lands              |
|    0A    |    0E   | 032CA8E | Scar's Darkness                                            | Pride Lands              |
|    0A    |    0F   | 032CA94 | The Savannah (Groundshaker)                                | Pride Lands              |
|    0A    |    10   | 032CA9A | Wildebeest Valley (Past)                                   | Pride Lands              |
|    0B    |    00   | 032CBC0 | Triton's Throne                                            | Atlantica                |
|    0B    |    01   | 032CBC6 | Ariel´s Grotto                                             | Atlantica                |
|    0B    |    02   | 032CBCC | Undersea Courtyard (Day)                                   | Atlantica                |
|    0B    |    03   | 032CBD2 | Undersea Courtyard (Dawn)                                  | Atlantica                |
|    0B    |    04   | 032CBD8 | The Palace: Performance Hall                               | Atlantica                |
|    0B    |    05   | 032CBDE | Sunken Ship                                                | Atlantica                |
|    0B    |    06   | 032CBE4 | The Shore (Day)                                            | Atlantica                |
|    0B    |    07   | 032CBEA | The Shore (Night)                                          | Atlantica                |
|    0B    |    08   | 032CBF0 | The Shore (Dawn)                                           | Atlantica                |
|    0B    |    09   | 032CBF6 | Wrath of the Sea                                           | Atlantica                |
|    0B    |    0A   | 032CBFC | Wedding Ship                                               | Atlantica                |
|    0C    |    00   | 032CD40 | Audience Chamber                                           | Disney Castle            |
|    0C    |    01   | 032CD46 | Library                                                    | Disney Castle            |
|    0C    |    02   | 032CD4C | Colonnade                                                  | Disney Castle            |
|    0C    |    03   | 032CD52 | Courtyard                                                  | Disney Castle            |
|    0C    |    04   | 032CD58 | The Hall of the Cornerstone (Dark)                         | Disney Castle            |
|    0C    |    05   | 032CD5E | The Hall of the Cornerstone (Light)                        | Disney Castle            |
|    0C    |    06   | 032CD64 | Gummi Hangar                                               | Disney Castle            |
|    0C    |    07   | 032CD6A | The Wilderness                                             | Disney Castle            |
|    0D    |    00   | 032CEC0 | Cornerstone Hill                                           | Timeless River           |
|    0D    |    01   | 032CEC6 | Pier                                                       | Timeless River           |
|    0D    |    02   | 032CECC | Waterway                                                   | Timeless River           |
|    0D    |    03   | 032CED2 | Wharf                                                      | Timeless River           |
|    0D    |    04   | 032CED8 | Lilliput                                                   | Timeless River           |
|    0D    |    05   | 032CEDE | Building Site                                              | Timeless River           |
|    0D    |    06   | 032CEE4 | Scene of the Fire                                          | Timeless River           |
|    0D    |    07   | 032CEEA | Mickey´s House                                             | Timeless River           |
|    0D    |    08   | 032CEF0 | Villain´s Vale                                             | Timeless River           |
|    0E    |    00   | 032D040 | Halloween Town Square                                      | Halloween Town           |
|    0E    |    01   | 032D046 | Dr. Finklestein´s Lab                                      | Halloween Town           |
|    0E    |    02   | 032D04C | Graveyard                                                  | Halloween Town           |
|    0E    |    03   | 032D052 | Curly Hill                                                 | Halloween Town           |
|    0E    |    04   | 032D058 | Hinterlands                                                | Halloween Town           |
|    0E    |    05   | 032D05E | Yuletide Hill                                              | Halloween Town           |
|    0E    |    06   | 032D064 | Candy Cane Lane                                            | Halloween Town           |
|    0E    |    07   | 032D06A | Christmas Tree Plaza                                       | Halloween Town           |
|    0E    |    08   | 032D070 | Santa´s House                                              | Halloween Town           |
|    0E    |    09   | 032D076 | Toy Factory: Shipping and Receiving                        | Halloween Town           |
|    0E    |    0A   | 032D07C | Toy Factory: The Wrapping Room                             | Halloween Town           |
|    0F    |    00   | 032D1C0 | World Map                                                  | World Map                |
|    10    |    00   | 032D340 | Rampart                                                    | Port Royal               |
|    10    |    01   | 032D346 | Harbor                                                     | Port Royal               |
|    10    |    02   | 032D34C | Town                                                       | Port Royal               |
|    10    |    03   | 032D352 | The Interceptor                                            | Port Royal               |
|    10    |    04   | 032D358 | The Interceptor: Ship´s Hold                               | Port Royal               |
|    10    |    05   | 032D35E | The Black Pearl                                            | Port Royal               |
|    10    |    06   | 032D364 | The Black Pearl: Captain´s Stateroom                       | Port Royal               |
|    10    |    07   | 032D36A | The Interceptor                                            | Port Royal               |
|    10    |    08   | 032D370 | Isla de Muerta: Rock Face (1st Visit with The Interceptor) | Port Royal               |
|    10    |    09   | 032D376 | Isla de Muerta: Cave Mouth                                 | Port Royal               |
|    10    |    0A   | 032D37C | Isla de Muerta: Treasure Heap                              | Port Royal               |
|    10    |    0B   | 032D382 | Ship Graveyard: The Interceptor´s Hold                     | Port Royal               |
|    10    |    0C   | 032D388 | Isla de Muerta: Powder Store                               | Port Royal               |
|    10    |    0D   | 032D38E | Isla de Muerta: Moonlight Nook                             | Port Royal               |
|    10    |    0E   | 032D394 | Ship Graveyard: Seadrift Keep                              | Port Royal               |
|    10    |    0F   | 032D39A | Ship Graveyard: Seadrift Row                               | Port Royal               |
|    10    |    10   | 032D3A0 | Isla de Muerta: Rock Face (2nd Visit)                      | Port Royal               |
|    10    |    11   | 032D3A6 | Isla de Muerta: Treasure Heap                              | Port Royal               |
|    10    |    12   | 032D3AC | The Black Pearl                                            | Port Royal               |
|    10    |    13   | 032D3B2 | The Black Pearl                                            | Port Royal               |
|    10    |    14   | 032D3B8 | The Black Pearl                                            | Port Royal               |
|    10    |    15   | 032D3BE | The Interceptor                                            | Port Royal               |
|    10    |    16   | 032D3C4 | The Interceptor                                            | Port Royal               |
|    10    |    17   | 032D3CA | The Black Pearl: Captain´s Stateroom                       | Port Royal               |
|    10    |    18   | 032D3D0 | Harbor                                                     | Port Royal               |
|    10    |    19   | 032D3D6 | Isla de Muerta: Rock Face (1st Visit with The Black Pearl) | Port Royal               |
|    11    |    00   | 032D4C0 | Pit Cell                                                   | Space Paranoids          |
|    11    |    01   | 032D4C6 | Canyon                                                     | Space Paranoids          |
|    11    |    02   | 032D4CC | Game Grid                                                  | Space Paranoids          |
|    11    |    03   | 032D4D2 | Dataspace                                                  | Space Paranoids          |
|    11    |    04   | 032D4D8 | I/O Tower: Hallway                                         | Space Paranoids          |
|    11    |    05   | 032D4DE | I/O Tower: Communications Room                             | Space Paranoids          |
|    11    |    06   | 032D4E4 | Simulation Hangar                                          | Space Paranoids          |
|    11    |    07   | 032D4EA | Solar Sailer Simulation                                    | Space Paranoids          |
|    11    |    08   | 032D4F0 | Central Computer Mesa                                      | Space Paranoids          |
|    11    |    09   | 032D4F6 | Central Computer Core                                      | Space Paranoids          |
|    11    |    0A   | 032D4FC | Solar Sailer Simulation                                    | Space Paranoids          |
|    11    |    0B   | 032D502 | Solar Sailer Simulation                                    | Space Paranoids          |
|    12    |    00   | 032D640 | Where Nothing Gathers                                      | The World that Never Was |
|    12    |    01   | 032D646 | Alley to Between                                           | The World that Never Was |
|    12    |    02   | 032D64C | Fragment Crossing                                          | The World that Never Was |
|    12    |    03   | 032D652 | Memory´s Skyscraper                                        | The World that Never Was |
|    12    |    04   | 032D658 | The Brink of Despair                                       | The World that Never Was |
|    12    |    05   | 032D65E | The Soundless Prison                                       | The World that Never Was |
|    12    |    06   | 032D664 | Nothing´s Call                                             | The World that Never Was |
|    12    |    07   | 032D66A | Crooked Ascension (Going Up)                               | The World that Never Was |
|    12    |    08   | 032D670 | Crooked Ascension (Going Down)                             | The World that Never Was |
|    12    |    09   | 032D676 | Twilight´s View                                            | The World that Never Was |
|    12    |    0A   | 032D67C | Hall of Empty Melodies (Lower Level)                       | The World that Never Was |
|    12    |    0B   | 032D682 | Hall of Empty Melodies (Upper Level)                       | The World that Never Was |
|    12    |    0C   | 032D688 | Naught´s Skyway                                            | The World that Never Was |
|    12    |    0D   | 032D68E | Proof of Existence                                         | The World that Never Was |
|    12    |    0E   | 032D694 | Havoc´s Divide                                             | The World that Never Was |
|    12    |    0F   | 032D69A | Addled Impasse                                             | The World that Never Was |
|    12    |    10   | 032D6A0 | Naught´s Approach                                          | The World that Never Was |
|    12    |    11   | 032D6A6 | Ruin and Creation´s Passage                                | The World that Never Was |
|    12    |    12   | 032D6AC | The Altar of Naught                                        | The World that Never Was |
|    12    |    13   | 032D6B2 | Memory´s Contortion                                        | The World that Never Was |
|    12    |    14   | 032D6B8 | The World of Nothing (Xemnas II)                           | The World that Never Was |
|    12    |    15   | 032D6BE | Station of Awakening (Roxas)                               | The World that Never Was |
|    12    |    16   | 032D6C4 | The World of Nothing (Dragon Xemnas)                       | The World that Never Was |
|    12    |    17   | 032D6CA | The World of Nothing (Armor Xemnas II)                     | The World that Never Was |
|    12    |    18   | 032D6D0 | The World of Nothing (Armor Xemnas I)                      | The World that Never Was |
|    12    |    19   | 032D6D6 | The World of Nothing (Core)                                | The World that Never Was |
|    12    |    1A   | 032D6DC | The World of Nothing (Cylinders)                           | The World that Never Was |
|    12    |    1B   | 032D6E2 | The World of Nothing (Part I)                              | The World that Never Was |
|    12    |    1C   | 032D6E8 | The World of Nothing (Part II)                             | The World that Never Was |
|    12    |    1D   | 032D6EE | Altar of Naught (No Kingdom Hearts Moon)                   | The World that Never Was |