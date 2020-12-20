Each character's level has 16 (0x10) bytes. Bytes 00-03 are the EXP required to level up (cumulative). Bytes 04-07 are stats at that particular level. Bytes 08-09, 0A-0B, and 0C-0D are rewards for sword, shield, and staff respectively.

# Explanation for Level's Stats

```
//AA: AP, BB: Defense, CC: Magic, DD: Strength
patch=1,EE,2XXXXXXX,extended,AABBCCDD
//AP gives 1.5x rounded down for Critical mode.
```

Notes:
- AP gives 1.5x rounded down for Critical mode.
- Stats here are not including the boosts and equipment bonuses.
- Stats here are the stats the character is supposed to have at that level and ignores the stats from all other levels.

For example:

```
patch=1,EE,21D0B6BC,extended,08162861
patch=1,EE,21D0B6CC,extended,01869284
```

These codes will give Sora base 97 Str, 40 Mag, 22 Def, 8 AP for Level 2 before changing them to 132 Str, 146 Mag, 134 Def, 1 AP for Level 3. The stats CAN decrease, so make sure to fill up every single level's stats.

# Addresses

Addresses shown below are for the start of the blocks for lv 1 (aka required EXP for lv2). Next level's blocks come immediately after.

```
patch=1,EE,21D0B6A8,extended,XXXXXXXX //Sora
patch=1,EE,21D0BCDC,extended,XXXXXXXX //Donald
patch=1,EE,21D0C310,extended,XXXXXXXX //Goofy
patch=1,EE,21D0C944,extended,XXXXXXXX //Mickey
patch=1,EE,21D0CF78,extended,XXXXXXXX //Auron
patch=1,EE,21D0D5AC,extended,XXXXXXXX //Mulan
patch=1,EE,21D0DBE0,extended,XXXXXXXX //Aladdin
patch=1,EE,21D0E214,extended,XXXXXXXX //Jack Sparrow
patch=1,EE,21D0E848,extended,XXXXXXXX //Beast
patch=1,EE,21D0EE7C,extended,XXXXXXXX //Jack Skellington
patch=1,EE,21D0F4B0,extended,XXXXXXXX //Simba
patch=1,EE,21D0FAE4,extended,XXXXXXXX //Tron
patch=1,EE,21D10118,extended,XXXXXXXX //Riku
```

Note: EXP required is cumulative. If it is less than the EXP required for previous level, you level up instantly. It is impossible to level down without codes.

# A Python Script

This script creates a .pnach file with codes that set everyone's EXP requirements into the formula inputted. Default Sora's EXP requirements are included. Honestly it's here because why not.

```
import struct
base = [40,100,184,296,
        440,620,840,1128,1492,
        1940,2480,3120,3902,4838,
        5940,7260,8814,10618,12688,
        15088,17838,20949,24433,28302,
        32622,37407,42671,48485,54865,
        61886,69566,77984,87160,97177,
        108057,119887,132691,146560,161520,
        177666,195026,213699,233715,255177,
        278117,302642,328786,356660,386378,
        417978,450378,483578,517578,552378,
        587978,624378,661578,699578,738378,
        777978,818378,859578,901578,944378,
        987978,1032378,1077578,1123578,1170378,
        1217978,1266378,1315578,1365578,1416378,
        1467978,1520378,1573578,1627578,1682378,
        1737978,1794378,1851578,1909578,1968378,
        2027978,2088378,2149578,2211578,2274378,
        2337978,2402378,2467578,2533578,2600378,
        2667978,2736378,2805578,2875578] #Sora's base EXP requirements

def make(name,start):
    output.write('//'+name+'\n')
    output.write('patch=1,EE,E062FFFF,extended,0032BAE0\n')
    print(name)
    
    for a in range(98):
        value   = 13*(a+2)**2.1 #Insert New Formula Here
        value   = round(value)
        #print(a+2, round(base[a]/3) - value) #How Much EXP you saved
        value   = hex(value)[2:]
        value   = value.upper()
        value   = value.zfill(8)
        address = int(start,16) + 16*a
        address = hex(address)[2:]
        address = address.upper()
        output.write('patch=1,EE,'+address+',extended,'+value+'\n')
    output.write('\n')

output = open('New EXP Requirements.pnach','w')
make('Sora','21D0B6A8')
make('Donald','21D0BCDC')
make('Goofy','21D0C310')
make('Mickey','21D0C944')
make('Auron','21D0CF78')
make('Mulan','21D0D5AC')
make('Aladdin','21D0DBE0')
make('Jack Sparrow','21D0E214')
make('Beast','21D0E848')
make('Jack Skellington','21D0EE7C')
make('Simba','21D0F4B0')
make('Tron','21D0FAE4')
make('Riku','21D10118')
output.close()
```