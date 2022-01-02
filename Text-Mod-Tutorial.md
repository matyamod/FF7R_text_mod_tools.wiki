In this tutorial, you replace "PRESS ANY BUTTON..." in the title screen with "Hello, World!".<br>
<br>
![tutorial1](https://user-images.githubusercontent.com/69258547/147870676-673b62fe-bc39-4bbf-92ee-974cd6314951.png)<br>
<br>
## 0. Tools
You will need the following tools
- FF7R text mod tools (download from [here](https://github.com/matyalatte/FF7R_text_mod_tools/releases))
- Unpacking tool (e.g. QuickBMS)
- Packing tool (e.g. UnrealPak)
- Text editor (Whatever you want to use)

## 1. Unpack Resources
Unpack `pakchunk0_s24-WindowsNoEditor.pak` and open `End\Content\GameContents\Text\(your display language)\`.<br>
`Resident_TxtRes.uasset` and `Resident_TxtRes.uexp` are the files you will replace.<br>
<br>
![tutorial2](https://user-images.githubusercontent.com/69258547/147870781-4c6469f2-c028-4327-adb3-07b65c5c67a9.png)<br>
<br>
## 2. Convert .uexp to .json
Drug and Drop `Resident_TxtRes.uexp` to `uexp_to_json.bat`.<br>
`.\json\Resident_TxtRes.json` will be generated.<br>
<br>
![tutorial3](https://user-images.githubusercontent.com/69258547/147870784-0650fe17-f021-4abf-8e97-46e76885b5ce.png)<br>
<br>
## 3. Edit .json
Open `.\json\Resident_TxtRes.json` and replace `PRESS ANY BUTTON TO CONTINUE` with `Hello, World!`.<br>

<br>

![tutorial6](https://user-images.githubusercontent.com/69258547/147871039-60231323-fc99-4924-8d6f-ffcbd77d3208.png)<br>
<br>

## 4. Convert .json to .uexp
Drug and Drop `Resident_TxtRes.uexp` to `json_to_uexp.bat`. (Not `uexp_to_json.bat`!)<br>
New `Resident_TxtRes.uasset` and `Resident_TxtRes.uexp` will be generated in `.\new_uexp\`.<br>

![tutorial8](https://user-images.githubusercontent.com/69258547/147871219-772b8d7b-b250-401c-acd0-c3cd3801feb5.png)<br>
<br>

## 5. Pack a New Asset
Pack the asset in `.\new_uexp\` and put .pak into the Paks folder.

## 6. Done!
![tutorial9](https://user-images.githubusercontent.com/69258547/147870697-cbadcca3-afcb-4803-93d5-348ec601362a.png)