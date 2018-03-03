## [![](https://i.imgur.com/ou0wy1S.png)](https://github.com/theAsmodai/metamod-r/wiki/English-version) Back

### debuglevel 
 
| **var** | debuglevel 
| :----- | -----:
| **type** | int
| **contains** | from 0 to 42
| **default** | 0
| **overridden** |  `+localinfo mm_debug <число>`
| **example** | `debuglevel 0`
| **description** | Sets the initial debugging level for metamod (same as cvar "meta_debug"). Where `<number>` is an integer, 0 and up. Default is normally 0.  If hlds is run with "-dev", default is 3.

### gamedll
| **var** | gamedll
| :----- | -----:
| **type** | string
| **contains** | `<path>`
| **default** | null
| **overridden** |  `+localinfo mm_gamedll <путь>`
| **example** |  `gamedll dlls/hl.dll`, `gamedll ../podbot/podbot.dll`, `gamedll /home/bots/dlls/mybot.dll`
| **description** | Overrides the auto-detected gamedll, in particular for bots. Where `<path>` is an absolute path, or a path relative to the gamedir. Default is empty, with gamedll being auto-recognized based on the gamedir.

### exec_cfg 
| **var** | exec_cfg 
| :----- | -----:
| **Тип** | string
| **type** | `<file>`
| **default** | `addons/metamod/exec.cfg`
| **overridden** |  `+localinfo mm_execcfg <файл>`
| **example** |  `exec_cfg configs/debugging.cfg`, `exec_cfg ../clan/match.cfg`
| **description** | Overrides the default filename containing hlds commands to run just after loading Metamod. Where `<file>` is a path relative to the gamedir.  Note!  This CANNOT be an absolute path, as hlds will not "exec" absolute pathnames.
 
### clientmeta 
| **var** | clientmeta 
| :----- | -----:
| **type** | bool
| **contains** | <yes/no>
| **default** | `yes`
| **overridden** |  `+localinfo mm_clientmeta <yes/no>`
| **example** |  `clientmeta yes`, `clientmeta no`
| **description** | Setting to disable or enable Metamod's client commands ('meta list' and 'meta version'). Extra setting for "Metamod+All-Mod-Support Patch". 

### dynalign_list
| **var** | clientmeta 
| :----- | -----:
| **type** | bool
| **contains** | <yes/no>
| **default** | `no`
| **overridden** |   
| **example** |  `dynalign_list yes`, `dynalign_list no`
| **description** | Setting to disable or enable plugins list dynamic alignment into output.  **NOTE**: This option affect's on incorrect parse from HLSW on Tab `Metamod Plugins`.