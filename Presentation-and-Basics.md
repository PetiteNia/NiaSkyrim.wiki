# Test Header

-Presentation
First time user : basic knowledge
2-Setting up the base game installation
a) Setting Mod Organiser 2
- install mo2
-GlobalInstance
b) Clean install of Skyrim

-Install through Steam like you would normally do. (Game version is 1.6.640.0)
-Lauch the game and download Creation Club Contents. 
-DISABLE AUTOMATIC UPDATES : Navigate 
-Run the downgrade patcher-Best of Both by halgari (Link here :https://www.nexusmods.com/skyrimspecialedition/mods/57618?tab=files&file_id=318087). This will revert skyrim’s game code to version 1.5.97.0
-Check that your game executor is version 1.5.97.0
c) Installing SKSE
Download Script Extender at the following link : 
https://skse.silverlock.org/. Extract the archived and open it. Copy the following content : 
-Data
-src
-skse64_1_5_97.dll
-skse64_loader.exe
-skse64_steam_loader.dll

-GetSKSEVersion
data>skse>skse.ini
.ini File Settings 
[Display]
iTintTextureResolution=2048
[General]
ClearInvalidregistrations=1