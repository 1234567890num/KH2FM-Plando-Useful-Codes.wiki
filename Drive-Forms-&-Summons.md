# Drive Cheat Codes

```
//Use All Acquired Drive Forms Even Without Party Members
patch=1,EE,201C9A80,extended,0000102D

//Allow Party to Stay When Driving
patch=1,EE,201C99A0,extended,0000102D

//Allow Summoning Alone
patch=1,EE,201C9B5C,extended,0000102D

//No Anti-Form and no forcing of Final Form
patch=1,EE,201D6388,extended,0000102D
```

# Drive Rewards

| Level | Summon  | Valor   | Wisdom  | Limit   | Master  | Final   |
|:-----:|---------|---------|---------|---------|---------|---------|
|   2   | 1D1A1EE | 1D1A22E | 1D1A266 | 1D1A29E | 1D1A2D6 | 1D1A30E |
|   3   | 1D1A1F6 | 1D1A236 | 1D1A26E | 1D1A2A6 | 1D1A2DE | 1D1A316 |
|   4   | 1D1A2FE | 1D1A23E | 1D1A276 | 1D1A2AE | 1D1A2E6 | 1D1A31E |
|   5   | 1D1A206 | 1D1A246 | 1D1A27E | 1D1A2B6 | 1D1A2EE | 1D1A326 |
|   6   | 1D1A20E | 1D1A24E | 1D1A286 | 1D1A2BE | 1D1A2F6 | 1D1A32E |
|   7   | 1D1A216 | 1D1A256 | 1D1A28E | 1D1A2C6 | 1D1A2FE | 1D1A336 |

# EXP To Next Level

| Level | Summon  | Valor   | Wisdom  | Limit   | Master  | Final   |
|:-----:|---------|---------|---------|---------|---------|---------|
|   2   | 1D1A1F0 | 1D1A228 | 1D1A260 | 1D1A298 | 1D1A2D0 | 1D1A308 |
|   3   | 1D1A1F8 | 1D1A230 | 1D1A268 | 1D1A2A0 | 1D1A2D8 | 1D1A310 |
|   4   | 1D1A200 | 1D1A238 | 1D1A270 | 1D1A2A8 | 1D1A2E0 | 1D1A318 |
|   5   | 1D1A208 | 1D1A240 | 1D1A278 | 1D1A2B0 | 1D1A2E8 | 1D1A320 |
|   6   | 1D1A210 | 1D1A248 | 1D1A280 | 1D1A2B8 | 1D1A2F0 | 1D1A328 |
|   7   | 1D1A218 | 1D1A250 | 1D1A288 | 1D1A2C0 | 1D1A2F8 | 1D1A330 |

Note: Independent of EXP from previous levels.

# Drive Gauge Costs

```
patch=1,EE,01CCB6E0,extended,000000XX //Valor Form
patch=1,EE,01CCB710,extended,000000XX //Wisdom Form
patch=1,EE,01CD2D30,extended,000000XX //Limit Form
patch=1,EE,01CCB7A0,extended,000000XX //Master Form
patch=1,EE,01CCB7D0,extended,000000XX //Final Form
patch=1,EE,01CCB800,extended,000000XX //Anti Form
patch=1,EE,01CD0480,extended,000000XX //Chicken Little
patch=1,EE,01CCC370,extended,000000XX //Genie
patch=1,EE,01CCC3A0,extended,000000XX //Stitch
patch=1,EE,01CCEAA0,extended,000000XX //Peter Pan
patch=1,EE,01CD1740,extended,000000XX //Auto Valor
patch=1,EE,01CD1770,extended,000000XX //Auto Wisdom
patch=1,EE,01CD2D60,extended,000000XX //Auto Limit
patch=1,EE,01CD17A0,extended,000000XX //Auto Master
patch=1,EE,01CD17D0,extended,000000XX //Auto Final
```

# General Drive Gauge Codes

```
// Drive Bar Percentage Filled
patch=1,EE,01C6C900,extended,000000XX
```

Note: Values more than 100 will carry over to the next gauge(s).

```
// Current Drive Gauge
patch=1,EE,01C6C901,extended,000000XX
```

Notes:
- Putting a value above max will work just fine, but the game won't let you increase it normally (hitting, getting hit, drive recoveries).
- Also the game will restore it to normal max when it normally recovers all drive (going to world map, etc).
- Values above 9 will cause graphical glitches but are functionally fine.

```
// Max Drive Gauge
patch=1,EE,01C6C902,extended,000000XX
```

Note: Causes graphical glitches for values above 9.

```
// Remaining Form/Summon Time
patch=1,EE,21C6C904,extended,XXXXXXXX
// Max Form/Summon Time
patch=1,EE,21C6C908,extended,XXXXXXXX
```

Note: Both of these are floats. They're counted in frames where 1 gauge = 600 frames = 10 seconds.

```
// Maximum Form/Summon Gauge
patch=1,EE,0032F05B,extended,000000XX
```

Note: Purely cosmetic. Independent of Form/Summon Duration

# Current Form/Summon

```
// Current Form and Summon
patch=1,EE,1032F054,extended,0000SSFF
```

| FF | Form        | SS | Summon         |
|:--:|-------------|:--:|----------------|
| 00 | Base Sora   | 00 | Base Sora      |
| 01 | Valor Form  | 01 | Chicken Little |
| 02 | Wisdom Form | 02 | Genie          |
| 03 | Limit Form  | 03 | Stitch         |
| 04 | Master Form | 04 | Peter Pan      |
| 05 | Final Form  |    |                |
| 06 | Anti Form   |    |                |
| 07 | Mickey      |    |                |

Notes:
- Takes effect in room transitions. Requires the current & max time codes to work properly.
- Does not need actually obtain the respective form or charm.
- Trying to summon while a SS=00 code is active causes a softlock.
- Setting higher values for forms or summons causes glitches or softlocks.
- Mickey can't use pearl or his usual RC.
- Otherwise all forms and summons work as intended (including Anti Form's limitations).
- Driving and Summoning simultaneously eats up a large part of the memory, causing t-poses or softlocks.
- It'll also cause problems when reverting, though there's no problem if you revert them both simultaneously using another code.

```
// Genie's Form
patch=1,EE,0032F057,extended,000000FF // 
```

Notes:
- Takes effect in room transitions.

# Summon's Stats

```
patch=1,EE,0032F056,extended,000000XX //Current Summon Level
patch=1,EE,1032F214,extended,0000XXXX //Current Summon Level's EXP
```

Notes:
- Level can go up to 255, but putting it above 7 will cause graphical glitches. Functionally it'll still work as intended.
- EXP can carry over to the next level if you put too many. However, it won't bring you past whatever the normal level caps are at that moment.
- If the level were already above the cap, the EXP will be turned to 0 by the game.

# Drive Forms' Stats

| Offset | Type      | Content      |
|:------:|-----------|--------------|
|    0   | Short     | 2nd Keyblade |
|    2   | Byte      | Form Level   |
|    3   | Byte      | ???          |
|    4   | Int       | Form EXP     |
|    8   | Short[24] | Abilities    |

| Address | Form        |
|---------|-------------|
| 032EE24 | Valor Form  |
| 032EE5C | Wisdom Form |
| 032EE94 | Limit Form  |
| 032EECC | Master Form |
| 032EF04 | Final Form  |
| 032EF3C | Anti Form   |
| 032EF74 | Lion Sora   |
| 032F01C | DW Roxas    |

Notes:
- See notes from Summon's Stats above
- The abilities are all set to 0 AP, which means they can't be toggled.
- Don't have more than 80 abilities including all equipped Keyblades' and Base Sora's Passive abilities.
-

# Anti Form Codes

```
// Current Anti Points (aka Anti Form EXP)
patch=1,EE,2032EF40,extended,AAAAAAAA

// Anti Points' Effect
patch=1,EE,01D1A33D,extended,000000BB // Rank 1 Anti Form Chance (%) (Default 25%)
patch=1,EE,21D1A340,extended,CCCCCCCC // Rank 1 Points Threshold (Default 10)
patch=1,EE,01D1A345,extended,000000DD // Rank 2 Anti Form Chance (%) (Default 10%)
patch=1,EE,21D1A348,extended,EEEEEEEE // Rank 2 Points Threshold (Default 5)
patch=1,EE,01D1A34D,extended,000000FF // Rank 3 Anti Form Chance (%) (Default 0%)
```

# Default Form Abilities

Note: The "Remove Growth Ability Rewards" code uses the immediate unused ability slot.

| Ability | Valor Form        | Wisdom Form       | Limit Form       | Master Form    | Final Form         | Anti Form     | Lion Sora         | Dual-Wield Roxas | Mickey         |
|:-------:|-------------------|-------------------|------------------|----------------|--------------------|---------------|-------------------|------------------|----------------|
|    1    | High Jump         | Quick Run         | Dodge Roll       | Aerial Dodge   | Glide              | Anti Glide?   | Combo Plus        | Scan             | Air Combo Plus |
|    2    | Brave Shot        | Wisdom Shot       | Sonic Rave       | Master Srike   | Auto Assault       | Side Spin?    | Combo Plus        | Item Boost       | Scan           |
|    3    | Brave Beat        | Mobile Action     | Ars Arcanum      | Disaster       | Mobile Action      | No Experience | Air Combo Plus    | Defender         |                |
|    4    | Sonic Strike      | Magic Haste       | Strike Raid      | Master Magic   | Synch Blade        |               | Air Combo Plus    | Second Chance    |                |
|    5    | Sonic End         | Magic Spice       | Ragnarok         | Synch Blade    | Final Arcana       |               | Finishing Blast   | Once More        |                |
|    6    | Over the Horizon  | Retaliating Slash | Zantetsuken      | Endless Magic  | Final Strike       |               | Combo Upper       | Damage Control   |                |
|    7    | Omega Finale      | MP Hastega        | Ripple Drive     | MP Hastera     | Final Arts         |               | Aerial Impulse    | Damage Control   |                |
|    8    | Retaliating Slash | MP Hastega        | Hurricane Period | Air Combo Plus | Crime & Punishment |               | Retaliating Smash |                  |                |
|    9    | Synch Blade       |                   | Zantetsu Counter | Air Combo Plus | MP Haste           |               |                   |                  |                |
|    10   | Combo Plus        |                   | Reflect Combo    | Draw           |                    |               |                   |                  |                |
|    11   | Air Combo Plus    |                   | HP Gain          | Draw           |                    |               |                   |                  |                |
|    12   |                   |                   | Guard            |                |                    |               |                   |                  |                |
|    13   |                   |                   | Slapshot         |                |                    |               |                   |                  |                |
|    14   |                   |                   | Slide Dash       |                |                    |               |                   |                  |                |
|    15   |                   |                   | Aerial Sweep     |                |                    |               |                   |                  |                |
|    16   |                   |                   | MP Rage          |                |                    |               |                   |                  |                |
|    17   |                   |                   | Draw             |                |                    |               |                   |                  |                |
|    18   |                   |                   | Lucky Lucky      |                |                    |               |                   |                  |                |
|    19   |                   |                   | MP Haste         |                |                    |               |                   |                  |                |