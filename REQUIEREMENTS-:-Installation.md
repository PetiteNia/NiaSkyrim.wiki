
## SSE Engine Fixes 
-Part 1 : Regular mod  
-Part 2 : copy content into Skyrim SE folder

EngineFixes.toml :   
DisableChargenPrecache = false    (If you have installed racemenu)  
RegularQuicksaves = true  
MemoryManager = true     ( or true : reduce screen loading time but decrease fps)  
SaveGameMaxSize = true  
SleepWaitTime = true   

## SSE Fixes 

FPSFixPlugin.ini :  

ReplaceMutex=1  
ReplaceFormMap=0  
FixSlowTerrain=0  

## Skyrim Priority SE AE

Calculate your CPU affinity using the following website : https://bitsum.com/tools/cpu-affinity-calculator/  
Select the number of cores in your processor starting from 0. Then uncheck CPU 1 and CPU 3. Copy the code.  
My code (8 cores) :  
0x00000000000000F5  

Open PriorityMod.toml  
affinity = 0x00000000000000F5  

Launch the game. If there is any stutering or other issues, revert back affinity to 0.  

## Nemesis

Patch to select :  
-True Directionnal Movement - 360 Horse Archery  
-True Directionnal Movement - Procedural Leaning  
-True Directionnal Movement - Headtracking
