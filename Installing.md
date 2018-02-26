## [![](https://i.imgur.com/ou0wy1S.png)](https://github.com/theAsmodai/metamod-r/wiki/English-version) Back
Check out [list of supported games](https://github.com/theAsmodai/metamod-r/wiki/Supported-games) and make sure that there is your game in the list. _Don't be upset if it's not. After installation you can check the performance of **Metamod-r** with your `unsupported` mod after fine tuning by this [article](https://github.com/theAsmodai/metamod-r/wiki/Settings). There is a possibility that the game will start._

# Compatibility

Do not forget that **Metamod-r** is compatible only with the following server versions and operating systems.

| Original | ReHLDS | OS
|---------| -------|  -------|  
| `6xxx`, `7xxx` | `API 3.1+` | ![](https://i.imgur.com/AzhAYR4.png) ![](https://i.imgur.com/t23p9tU.png) |

# Installing on the game server
* Download the latest version of_** Metamod-r * * _ [![Download](https://camo.githubusercontent.com/2b15ec2fc402e02b66fde9eab7e896406caeddac/687474703a2f2f7265686c64732e6f72672f76657273696f6e2f6d6574616d6f642d2d722e737667)](http://teamcity.rehlds.org/guestAuth/downloadArtifacts.html?buildTypeId=Metamod_Publish&buildId=lastSuccessful) into any convenient place.
* Unzip the folder _**addons** * _ into your mod folder from the downloaded zip archive.![](https://i.imgur.com/ptx3MZx.png)
In case of any problem with determining the name of the directory, please refer to the summary table, which is represented by **[here](https://github.com/theAsmodai/metamod-r/wiki/Troubbleshouting)**._
* Find the 'liblist' file.gam`in the mod folder, make a backup copy of it (if you want) and open the file with any convenient text editor.
* Find `liblist ' in the file.gam 'strings containing' gamedll`and 'gamedll_linux'. For example, `Half-Life 1 would look like this:_
```
gamedll "dlls\hl.dll"
gamedll_linux "dlls/hl.so"
```
_as for `Counter-Strike 1.6`:_

```
gamedll "dlls\mp.dll"
gamedll_linux "dlls/cs.so"
```
* In the desired line replace the contents of the path to metamod-r:
_ _ For Windows versions of your server:_
```
gamedll "addons\metamod\metamod.dll"
```
_For Linux-versions of your server:_
```
gamedll_linux "addons/metamod/metamod_i386.so"
```
* Save the changes to `liblist.gam ' file.
* Installation * * Metamod-r** is completed.

# Check

After a successful installation of * * Metamod-r** you can check the performance by running the game server. In case of ** Metamod-r * * works the message will appear:
![](https://i.imgur.com/VScngBr.png)
If it doesn't,
![](https://i.imgur.com/HPKRiBF.png)
contact [the Troubleshooting guide](https://github.com/theAsmodai/metamod-r/wiki/Troubbleshouting).
![](https://i.imgur.com/ptx3MZx.png)