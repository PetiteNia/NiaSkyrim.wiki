# List of requierements
![](https://cdn.discordapp.com/attachments/1214537652695597057/1215073779525484584/Capturer.PNG?ex=65fb6ca4&is=65e8f7a4&hm=fbb16e69f426e9c8e80eb6e37caf9b2f62c33380d629adabac8955ccdfaf89f9&)

## Unofficial Skyrim Special Edition Patch USSEP
for skyrim 1.6.640 : v 4.2.9a  
for Skyrim 1.6.1130+ : v 4.3.0a

##   Adress Library 

Install the « All in one – 32[...]44 » archived with your mod manager(Mo2). Open the mod folden with your explorer. Go to SKSE>Plugins. Delete all the binaries except the one corrensponding to your version(1.5.97 for latest SE Build). 

## Powerofthree’s Tweaks

Install as a regular Mod. Then You can configure options in Powerofthree’s Tweaks’s Folder. Navigate through SKSE>Plugins and look for « po3_Tweaks.ini » file. If you can’t see this file, you must launch the game and it will be generated automatically. The generated file will appear in MO2 overwrite’s folder. Move its content to  Powerofthree’s Tweaks’s Folder. Then, modify the following text lines :  

Dynamic Snow Material = true  
Disable Water Ripples On Hover = true  
No Attack Messages = 3  
Grabbing Is Stealing = true  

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
