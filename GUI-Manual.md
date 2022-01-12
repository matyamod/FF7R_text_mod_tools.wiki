## 0. Introduction
FF7R Text Mod Tools has GUI support now!<br>
If you double-click `FF7R_text_mod_tools.exe`, the GUI window will be opened.<br>
<br>
There are 4 features in my tool.
- Exports text data
- Imports text data
- Makes dualsub mod
- Resizes subtitle widget

I will explain the details of each feature.<br>
If you want to use the tool with CLI, refer to [the CLI manual](https://github.com/matyalatte/FF7R_text_mod_tools/wiki/CLI-Manual)
<br>

## 1. Export Text Data
Exports text data from .uexp as .json or .txt.<br>
![gui_export](https://user-images.githubusercontent.com/69258547/148523887-4649f924-a467-4f55-bbdf-f36717eb99b0.png)<br>

### Usage
1. Select a .uexp file (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp` )
1. Select the export format (e.g. `.json` )
1. Click `Export` button and select the output folder.

## 2. Import Text Data
Imports text data from .json to .uexp.<br>
![gui_import](https://user-images.githubusercontent.com/69258547/148524738-558790fe-c3af-43c0-b9d2-5750ae1861cb.png)

### Usage
1. Select a .uexp file (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp` )
1. Select a .json file (e.g. `.\json\010-MAKO1_TxtRes.json` )
1. Click `Import` button and select the output folder.

## 3. Make Dualsub Mod
Merges (or swaps) subtitle data between 2 languages.<br>
I made [the Dualsub mod](https://www.nexusmods.com/finalfantasy7remake/mods/57) by this feature.<br>
![gui_dualsub](https://user-images.githubusercontent.com/69258547/148530127-5bf5e77c-dfa7-43be-8e34-fb05ef6792fa.png)

### Usage
1. Select a resource folder (where unpacked files are). (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor` )
1. Select a language you want to display.
1. Select another language you want to display.
1. If you want to swap subtitles instead of merging them, check `swap` option.
1. If you want to mod all text data in the game, check `all text` option.
1. Click `Make Dualsub` button. A mod folder (like `.\Dualsub_US_JP`) will be generated.

## 4. Resize Subtitle Box
Resizes subtitle widget.<br>
![gui_resize](https://user-images.githubusercontent.com/69258547/148525761-c85429c6-755f-4a07-95a0-eeafcfc572a4.png)

### Usage
1. Specify where `Subtitle00.uexp` is. (e.g. `D:\quickbms\pakchunk0_s22-WindowsNoEditor\Menu\Resident\Cinema\Subtitle00.uexp` )
1. Input width and height of subtitle widget.
1. If you click the preset buttons, the preset value will be inputted to `width` and `height`
1. Click `Resize` button.  `new_Subtitle00.uexp` will be generated.

### Example
width=930, height=500<br>
<img src="https://user-images.githubusercontent.com/69258547/147376970-76abaa35-dfaa-4b49-94ad-a7a3420c871e.png" alt="drawing" width="600"/>

## 5. Menu Bar
### Mode
You can change the mode form the mode menu.<br>
![gui_mode](https://user-images.githubusercontent.com/69258547/148526546-1e0b5afc-3e26-4084-948b-52aa47b01530.png)

### Help
You can open some URLs form the help menu.<br>
![gui_help](https://user-images.githubusercontent.com/69258547/148526642-b6f43236-5497-44f5-aaf3-ccfe144c39a6.png)