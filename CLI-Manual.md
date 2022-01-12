## 0. Introduction
There are 4 features in my tool.
- Exports text data
- Imports text data
- Makes dualsub mod
- Resizes subtitle widget

I will explain the details of each feature.<br>
If you want to use the tool with GUI, refer to [the GUI manual](https://github.com/matyalatte/FF7R_text_mod_tools/wiki/GUI-Manual)
<br>

## 1. Export Text Data
Exports text data from .uexp as .json or .txt.<br>
### Usage

```
FF7R_text_mod_tools.exe --mode=mode --uexp=uexp [options]
```
- mode: specifies extention. "uexp2json" and "uexp2txt" are available.
- uexp: uexp file (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp`)
- --out_dir= : output folder

### Example 
```
set uexp=D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp
FF7R_text_mod_tools.exe --mode=uexp2json --uexp=%uexp% --out_dir=json
```

### Batch Files
There are 2 batch files (`uexp_to_json.bat` and `uexp_to_txt.bat`) for exporting text data.<br>
If you drop .uexp files onto the .bat files, .json or .txt files will be generated.<br>
<br>

## 2. Import Text Data
Imports text data from .json to .uexp.<br>

### Usage

```
FF7R_text_mod_tools.exe --mode="json2uexp" --uexp=uexp --json=json [options]
```
- uexp: uexp file (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp`)
- json=: json file (e.g. `.\json\010-MAKO1_TxtRes.json`)
- --out_dir= : output folder

### Example 
```
set uexp=D:\quickbms\pakchunk0_s24-WindowsNoEditor\End\Content\GameContents\Text\US\010-MAKO1_TxtRes.uexp
set json=.\json\010-MAKO1_TxtRes.json
FF7R_text_mod_tools.exe --mode=json2uexp --uexp=%uexp% --json=%json% --out_dir=new_uexp
```

### Batch File
There is a batch file (`json_to_uexp.bat`) for importing text data.<br>
If you drop .uexp files onto the .bat file, new .uexp files will be generated.<br>
<br>

## 3. Make Dualsub Mod
Merges (or swaps) subtitle data between 2 languages.<br>
I made [the Dualsub mod](https://www.nexusmods.com/finalfantasy7remake/mods/57) by this feature.<br>

### Usage

```
FF7R_text_mod_tools.exe --mode="dualsub" --pak_dir=pak_dir --lang1=lang1 --lang2=lang2 [options]
```
- pak_dir: where unpacked files are (e.g. `D:\quickbms\pakchunk0_s24-WindowsNoEditor`)
- lang1: a language you want to display
- lang2: another language you want to display
- --mod_name= : specifies mod name
- --just_swap: swaps subtitles instead of merging them
- --save_as_json: not only makes mod files, but also exports as json
- --save_as_txt: not only makes mod files, but also exports as txt
- --all: moddifies all text (not only subtitle, but also command, item descriptions, etc.) 

### Example
See `make_dualsub_mod.bat`.
If you run the batch file, a mod folder (like `.\Dualsub_US_JP`) will be generated.

## 4. Resize Subtitle Box
Resizes subtitle widget.<br>

### Usage
```
FF7R_text_mod_tools.exe --mode="resize" --uexp=uexp [options]
```
- uexp: where `Subtitle00.uexp` is (e.g. `D:\quickbms\pakchunk0_s22-WindowsNoEditor\Menu\Resident\Cinema\Subtitle00.uexp`)
- --width= : width of subtitle widget
- --height= : height of subtitle widget

### Example
```
set uexp=D:\quickbms\pakchunk0_s22-WindowsNoEditor\Menu\Resident\Cinema\Subtitle00.uexp
FF7R_text_mod_tools.exe --mode=resize --uexp=%uexp% --width=930 --height=500
```
<img src="https://user-images.githubusercontent.com/69258547/147376970-76abaa35-dfaa-4b49-94ad-a7a3420c871e.png" alt="drawing" width="600"/>
<br>
If you run the script, `new_Subtitle00.uexp` will be generated .

### Batch File
There is a batch file (`resize_subtitle_box.bat`) for resizing subtitle widget.<br>
If you drop .uexp files onto the .bat file, new .uexp files will be generated.<br>
<br>