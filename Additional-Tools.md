# NoBling
https://github.com/No-Bling/DOTA

NoBling is a modding tool to remove cosmetic items from the game. It's not updated anymore but still working to remove 99% of cosmetic items, I didn't include it in my patcher because it gives errors if dota2 updates making you use the tool again. You can install it alongside Minify if you want.

1. Run NoBling and patch mods you want
2. Go to `Steam\steamapps\common\dota 2 beta\game\dota_tempcontent`
3. Rename "pak01_dir.vpk" to "pak02_dir.vpk"
4. Move `pak02_dir.vpk" into "Steam\steamapps\common\dota 2 beta\game\dota_minify`
5. Done. 

- Note when you use NoBling and dota2 updates you sometimes get a `CDOTAEventSchema::Initialize()` error. You have to run NoBling again and repeat above steps again to fix it. For that reason I didn't integrate NoBling into Minify.

# CFG Files

## Executing
1. In dota2 options go to Hotkeys > Advanced Hotkeys and bind a key to "Console"
2. Open Console then to execute a CFG file type "exec myfile.cfg" or whatever your cfg file is named

## autoexec.cfg

[My CFG](https://github.com/robbyz512/dota2-minify/blob/stable/bin/misc-scripts/autoexec.cfg)

an autoexec.cfg is executed automatically on game start, you only need to execute it once. 

1. Navigate to dota 2 beta\game\dota\cfg
2. Create a file called autoexec.cfg
3. [List of Console Commands](https://dota2.fandom.com/wiki/List_of_Console_Commands)

## hidehud.cfg
Hides the HUD, it's useful for recording videos and taking screenshots

[hidehud.cfg](https://github.com/robbyz512/dota2-minify/blob/stable/bin/misc-scripts/hidehud.cfg)

# Autohotkey 
You can rebind and create macros with [AutoHotKey](https://www.autohotkey.com/docs/v1/), 

Rebind alt to spacebar
[rebind.ahk](https://github.com/robbyz512/dota2-minify/blob/stable/bin/misc-scripts/rebind.ahk)
- Enter key toggles it on/off so it's disabled while chatting
- Numpad5 toggles it on/off also




