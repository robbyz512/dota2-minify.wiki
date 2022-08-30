This wiki is still under development.

# File Structure
Read [VPK Basics](https://github.com/robbyz512/dota2-minify/wiki/Dota2-Modding-Tutorials#vpk-basics) first. You should understand what steam file extensions look like and what the VPK folder is.

In Minify mods are the folders you find in your "mods" directory. Every mod in Minify uses this structure.
```
ExampleMod
│   files
│   blacklist.txt
|   styling.txt    
```
***
## files 
These are files that will simply be put into the VPK. They should already be compiled.
***
## blacklist.txt 
Any paths you add here will be replaced by blank files, it is how you prevent sounds, particles, models, textures...etc from loading into the game. 
```
sounds\ambient\horn_dire.vsnd_c
sounds\ambient\horn_radiant.vsnd_c
```

- The supported files that can be replaced are extensions inside the **"bin/blank-files"** folder of the project.
- Minify validates you are using correct extensions in your paths.
- It _does not_ check if the path exists in the VPK so for example if you typed `path\to\randomfile.vsnd_c` it would still be created and no warnings will be shown so make sure you have no typos. Because validating every file is too slow although I plan to make a faster one later.
- lines beginning with # are treated as comments

### @@ prefix
Adding @@ **at the beginning** lets you use a URL to fetch paths from your text file online. This is useful if others are using your mods because you wouldn't need to send everyone your updated files.

```
@@https://www.example.com/blacklist.txt
```

### >> prefix
Adding >> **at the beginning** will blacklist everything in a folder in the VPK. 
```
>>particles\prime
```
- Be careful because dota might be adding files to your blacklisted folders in future updates. So use it on very specific folders that don't add new features.

***
## styling.txt
Apply your own custom CSS to the panorama and any other .vcss files steam uses. [Read the Panorama guide](https://github.com/nen2a/testing/wiki/Dota2-Modding-Tutorials#panorama)

### Example
```
panorama\styles\hud\dota_hud_top_bar @@ DOTATopBar{ui-scale: 75%;} #TimeOfDay{ui-scale: 125%;} #TimeOfDayBG{ui-scale: 125%;}
```
|Path|Divider|Style|
|-|:-:|-:|
| panorama\styles\hud\dota_hud_top_bar |  @@ | DOTATopBar{ui-scale: 75%;} #TimeOfDay{ui-scale: 125%;} #TimeOfDayBG{ui-scale: 125%;} |

- Minify validates styling.txt paths exist before extracting.
- It _does not_ validate your CSS because Panorama uses their own CSS rulesets and a validator would have to be written from scratch. If it doesn't work you probably made a typo. Test how everything looks with the Panorama first.
- It is possible to link a remote styling.txt like with blacklist.txt

***

# Create your first mod Tutorial
This wiki is still under development.

# Compiling Minify

<table>
  <thead>
    <tr>
      <th>Instance</th>
      <th>Branch</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Stable</td>
      <td>stable</td>
      <td>If you don't want to develop mods and don't want to help develop Minify then use this.</td>
    </tr>
    <tr>
      <td>Developer</td>
      <td>developer</td>
      <td>Lets you load in your own dota2 mods or other peoples mods.</td>
    </tr>
</table>

I recommend [Nuitka](https://nuitka.net/) since it makes one file executables very fast for python.

`Python 3.10.6`

`pip install -r requirements.txt`

`python -m nuitka  --onefile --enable-plugin=tk-inter --windows-disable-console --windows-icon-from-ico=bin/images/favicon.ico gui.pyw`

Extract files from decompiler.zip into project