Setting MP Costs without any conditionals will crash the game during bootup. They are never overwritten by the game other than during the bootup.

Numbers in brackets are the default MP costs.

# Spells

```
patch=1,EE,01CCBCE0,extended,000000XX //Fire     (0C)
patch=1,EE,01CCC8E0,extended,000000XX //Fira     (0C)
patch=1,EE,01CCC910,extended,000000XX //Firaga   (0C)
patch=1,EE,01CCBD40,extended,000000XX //Blizzard (0F)
patch=1,EE,01CCC940,extended,000000XX //Blizzara (0F)
patch=1,EE,01CCC970,extended,000000XX //Blizzaga (0F)
patch=1,EE,01CCBD10,extended,000000XX //Thunder  (12)
patch=1,EE,01CCC9A0,extended,000000XX //Thundara (12)
patch=1,EE,01CCC9D0,extended,000000XX //Thundaga (12)
patch=1,EE,01CCBD70,extended,000000XX //Cure     (FF)
patch=1,EE,01CCCA00,extended,000000XX //Cura     (FF)
patch=1,EE,01CCCA30,extended,000000XX //Curaga   (FF)
patch=1,EE,01CCD240,extended,000000XX //Magnet   (1E)
patch=1,EE,01CCD270,extended,000000XX //Magnera  (1E)
patch=1,EE,01CCD2A0,extended,000000XX //Magnega  (1E)
patch=1,EE,01CCD2D0,extended,000000XX //Reflect  (0A)
patch=1,EE,01CCD300,extended,000000XX //Reflera  (0A)
patch=1,EE,01CCD330,extended,000000XX //Reflega  (0A)
```

## Prevent Casting Spells when not Enough MP

```
patch=1,EE,0032F274,extended,000000YY //Bitmask
```

| Bitmask Value | Magic    |
|--------------:|----------|
|             1 | Fire     |
|             2 | Blizzard |
|             4 | Thunder  |
|             8 | Cure     |
|            10 | Magnet   |
|            20 | Reflect  |

Notes:
- All bitmask values shown are hexadecimal.
- Does not work when the magic costs more than your max MP.

# Limit Form Abilities

```
patch=1,EE,01CD3150,extended,000000XX //Strike Raid (41)
patch=1,EE,01CD3030,extended,000000XX //Sonic Blade (3C)
patch=1,EE,01CD2F10,extended,000000XX //Ragnarok    (50)
patch=1,EE,01CD30C0,extended,000000XX //Ars Arcanum (48)
```

# Limits

```
patch=1,EE,01CCC130,extended,000000XX //Twin Howl     (FF)
patch=1,EE,01CCC2B0,extended,000000XX //Bushido       (FF)
patch=1,EE,01CCCC40,extended,000000XX //Red Rocket    (FF) 
patch=1,EE,01CCE110,extended,000000XX //Whirli-Goof   (FF)
patch=1,EE,01CCE620,extended,000000XX //Comet         (FF)
patch=1,EE,01CCF040,extended,000000XX //Knocksmash    (FF)
patch=1,EE,01CCF160,extended,000000XX //Duck Flare    (FF)
patch=1,EE,01CCF280,extended,000000XX //Speedster     (FF)
patch=1,EE,01CCF3A0,extended,000000XX //Bluff         (FF)
patch=1,EE,01CCF730,extended,000000XX //WildCat       (FF)
patch=1,EE,01CCFCA0,extended,000000XX //Dance Call    (FF)
patch=1,EE,01CCFE80,extended,000000XX //Setup         (FF)
patch=1,EE,01CD0B40,extended,000000XX //Trinity Limit (FF)
patch=1,EE,01CD1AD0,extended,000000XX //Session       (FF)
```

Note: Pain & Panic Cup uses a different (with currently unknown addresses) MP costs. Changing them here doesn't affect it.