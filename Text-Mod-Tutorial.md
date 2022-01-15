In this tutorial, you will replace "PRESS ANY BUTTON..." in the title screen with "Hello, World!".<br>
<br>
![tutorial0](https://user-images.githubusercontent.com/69258547/147870676-673b62fe-bc39-4bbf-92ee-974cd6314951.png)<br>
<br>
## 0. Tools
You will need the following tools
- FF7R text mod tools (download from [here](https://github.com/matyalatte/FF7R_text_mod_tools/releases))
- Unpacking tool (e.g. [QuickBMS](http://aluigi.altervista.org/quickbms.htm) and [script](https://discord.com/channels/919508629646897234/919508630645137491/930559586048561153))
- Packing tool (e.g. [UnrealPak](https://discord.com/channels/919508629646897234/919508630645137491/923642487019561041))
- Text editor (Whatever you want to use)

If you can't access the links, you need to join [OpenFF7R](http://openff7r.com/) and get the Moral Support Role.


## 1. Unpack Resources
Unpack `pakchunk0_s24-WindowsNoEditor.pak` and open `End\Content\GameContents\Text\(your display language)\`.<br>
In this tutorial, you will replace `Resident_TxtRes.uasset` and `Resident_TxtRes.uexp`.<br>

![tutorial1](https://user-images.githubusercontent.com/69258547/148519993-9593f54e-32ff-4c4b-ab6f-dd277ae33297.png)<br>
\* You can also edit other text files (`*_TxtRes.uexp`) with my tool.<br>
<br>

## 2. Export as .json

Drug and Drop `Resident_TxtRes.uexp` onto `uexp_to_json.bat`.<br>
`./json/Resident_TxtRes.json` will be generated.<br>
<br>

![tutorial2](https://user-images.githubusercontent.com/69258547/148520054-6b4e31db-7d72-4e8e-87ae-7f5a9fdf1b65.png)<br>

<br>
You can also use GUI to export text data as `.json`.<br>

![gui_export](https://user-images.githubusercontent.com/69258547/148523887-4649f924-a467-4f55-bbdf-f36717eb99b0.png)<br>

If you want to use the tool with GUI, refer to [the GUI manual](https://github.com/matyalatte/FF7R_text_mod_tools/wiki/GUI-Manual)
<br>
<br>

## 3. Edit .json
Open `./json/Resident_TxtRes.json` and replace `PRESS ANY BUTTON TO CONTINUE` with `Hello, World!`.<br>

<br>

![tutorial3](https://user-images.githubusercontent.com/69258547/148520086-baac8883-8d40-456e-adf3-5bd361bd08d9.png)<br>
<br>

## 4. Import to .uexp

Drug and Drop `Resident_TxtRes.uexp` (not `.json` !) onto `json_to_uexp.bat`.<br>
New `Resident_TxtRes.uasset` and `Resident_TxtRes.uexp` will be generated in `./new_uexp/`.<br>

![tutorial4](https://user-images.githubusercontent.com/69258547/148520134-059518eb-dac5-460b-be9a-ae6a64ba8d34.png)

\* If you get `FileNotFoundError`, you should check the file name and path. `Resident_TxtRes.json` should be in `./json`, and `Resident_TxtRes.uasset` should be in the same directory as `Resident_TxtRes.uexp`.<br>
\* If you get `File extension error`, you may have dropped `.json` or `.uasset`. (You should drop `.uexp`.)
<br>

You can also use GUI to import text data from `.json`.<br>

![gui_import](https://user-images.githubusercontent.com/69258547/148524738-558790fe-c3af-43c0-b9d2-5750ae1861cb.png)<br>

If you want to use the tool with GUI, refer to [the GUI manual](https://github.com/matyalatte/FF7R_text_mod_tools/wiki/GUI-Manual)
<br>
<br>

## 5. Pack a New Asset
Make a mod folder (like `mymod/End/Content/GameContents/Text/(your display language)/`) and put the new asset into the mod folder.<br>
Then pack it with a packing tool.<br>
<br>
\* Actually, you don't need to duplicate the file tree of the resources (`End/Content/...`) if you set the configurations of UnrealPak correctly, but I won't explain that here.
<br>
## 6. Done!
Put the new mod file ( `.pak` ) into the Paks folder and run the game!
![tutorial6](https://user-images.githubusercontent.com/69258547/147870697-cbadcca3-afcb-4803-93d5-348ec601362a.png)