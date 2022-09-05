# Manually installing mods without Minify

If you are having problems patching you can manually load VPK files. 

I don't recommend this because the mods in these VPK might be buggy and outdated. (Minify patches latest files correctly)

But if Minify is not working you can try this a temporary solution.

1. [Download mods.zip](https://www.mediafire.com/file/2xvihnxe29m2lsl/mods.zip/file) (Password: minify)

2. Put the mod files you want inside "VPKCREATOR/pak01_dir" do not copy the mod folder name but the folders inside it. For example if you want "auto accept match" then open that folder and put panorama in there.

3. Run file "Create vpk-archive from pak01_dir folder.bat"

4. Copy created file "pak01_dir.vpk" and paste it inside "Steam\steamapps\common\dota 2 beta\game\dota_minify\" (create the folder if it doesn't exist)

5. Open "Steam\steamapps\common\dota 2 beta\game\dota\gameinfo.gi" and under the line that says "Game_LowViolence" add these two lines

![](https://i.imgur.com/CYhIW36.png)

after saving gameinfo.gi do not forget to patch it with Dota2Patcher https://github.com/Wolf49406/Dota2Patcher

<hr>

Please do not report bugs about the mods if you are manually loading them.



