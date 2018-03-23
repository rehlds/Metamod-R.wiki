## [![](https://i.imgur.com/ou0wy1S.png)](https://github.com/theAsmodai/metamod-r/wiki/English-version) Back

# Connection of the plugins in plugins.ini
As example we will use a mythical plugin `metaPlugin`. Installation of other plugins is similar.
 
* Create the `plugins.ini` file in the `addons\metamod`folder (in case of absence of this file)
* Create a folder for the new plugin in the `addons` folder._For example, **meta Plugin** folder._
* * Put your plugin `metaPlugin.dll` (or `meta Plugin.so`) to the created folder `addons\metamod\metaplugins`.
* Open the `plugins.ini` file from the `metamod` folder with any text editor.
* * To connect the plugin `metaPlugin.dll`(or `meta Plugin.so`) write the following lines to the `plugins file.ini`:

_ For Windows versions of your server:_
```
win32 addons\metaPlugin\metaPlugin.dll
```
_ For Linux versions of your server:_
```
linux addons/metaPlugin/metaPlugin.so
```
* Save your file `plugins.ini` and launch the server.
* The installation is **completed**.

_Вы можете проверить, что плагин работает, набрав в консоли сервера `meta list`._
![](https://i.imgur.com/1fVXBzc.png)

Если такого не наблюдается,
![](https://i.imgur.com/nGXAokG.png)
обратитесь к [руководству по устранению неполадок](https://github.com/theAsmodai/metamod-r/wiki/Troubbleshouting).

# Список консольных команд
Команда пишется в связке с приставкой `meta`. _Например, `meta version`_.
 
     version                - отобразить информацию о версии metamod
     list                   - отобразить список загруженных плагинов
     game                   - отобразить информацию о gamedll (список зарегистрированных msg, их id и размер)
     cmds                   - список консольных команд, добавленных сторонними плагинами
     cvars                  - список cvar, добавленных сторонними  плагинами
     refresh                - перезагрузить metamod-r
     config                 - конфигурация из  config.ini 
     load <name>            - найти и загрузить плагин по указанному пути
     unload <plugin>        - выгрузить указанный плагин
     reload <plugin>        - перезагрузить указанный плагин
     info <plugin>          - отобразить подробную информацию об указанном плагине
     pause <plugin>         - приостановить работу плагина
     unpause <plugin>       - возобновить работу всех остановленных плагинлв
     retry <plugin>         - повторить попытку неудачной загрузки плагина
     clear <plugin>         - выгрузить из памяти неудачно загруженный плагин
     force_unload <plugin>  - принудительная выгрузка плагина
     require <plugin>       - выключить сервер, если указанный плагин не запущен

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