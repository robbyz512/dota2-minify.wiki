**:construction: This page is under construction. :construction:**

## Dota2 Workshop Tools
https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools

## VPK basics
VPK files are how assets are loaded into the game and also how all assets in dota2 are loaded, VPK files are not hacks and will never get anyone banned because they are part of the development process for the modding community to create custom arcade maps and cosmetics, which thousands of people are doing and Valve teaches how to do on their wiki. As modders we only get a warning that they are disabled when trying to use them in online matchmaking. (which can easily be bypassed with tools like [dota2patcher](https://github.com/Wolf49406/Dota2Patcher/releases))

### (With Minify installed) How to add VPK file
If you have Minify already then adding vpk files is fast.

Go to `Steam\steamapps\common\dota 2 beta\game\dota_minify`

Rename your other vpk file to "pak02_dir.vpk" and drop it in that folder

Done.

### (Without Minify) How to add VPK file

Go to `Steam\steamapps\common\dota 2 beta\game` 

Create a new folder in the game folder called called `dota_modz` or call it anything you want.

Open `Steam\steamapps\common\dota 2 beta\game\dota\gameinfo.gi`

![](https://i.imgur.com/HVYlL8U.png)

Add these two lines below "Game_LowViolence"

Drag your vpk file into `dota_modz` folder and name the vpk file "pak01_dir.vpk"  

Done.

## You can have as many vpk files as you want if you name them numerically like below.

![](https://i.imgur.com/MSk5Dm7.jpg)

## How to decompile and recompile
## Panorama 
## VConsole
## Particle Editor