*This repo is largely retired from active updates.*

DX8 and DX9 MO2 profile for GAMMA. If you know what you're doing, just grab `modorder.txt` directly.

## GAMMA 0.9.5 Known Issues

DX8 and DX9 works **with some significant bugs**. Report other bugs and issues in the base GAMMA support channel on Discord.

- **FIX** MBSS Grot missing shaders: Find the "490- MSBS Grot - Bert" mod in MO2, and reinstall it _with_ the DX9 patch option enabled.
- **Crash** on equipping SVT-40
- **Crash** on equipping Mosin from the starting loadout. Potential fix mod (untested by me): [GAMMA 0.9.5 DX8/DX9 Fix Pack + Mosin Nagant Port](https://www.moddb.com/mods/stalker-anomaly/addons/gamma-095-dx8dx9-fix-pack-mosin-nagant-port)
- Missing gun textures especially for newer/3DSS-modified guns
- Missing gun icons especially for newly added guns

## Installation

1. Download the attached file [from the Releases tab](https://github.com/veerserif/gamma-dx8-and-dx9/releases)
2. **Close MO2!** This is very important otherwise you will have to redo these steps!
3. Open the file, and find the folder `G.A.M.M.A. DX8 and DX9 - 0.9.5.1`
4. Extract it to `your GAMMA folder/profiles` (it should create a new folder called `G.A.M.M.A. DX8 and DX9 - 0.9.5.1`)
   > Make sure there is **no subfolder** in your `profiles` folder - the profile folder is called `GAMMA DX8 and DX9 - 0.9.5.1` and NOT anything else
5. Open MO2
6. Select the "GAMMA DX8 and DX9 - 0.9.5.1" mod profile. You should have **582** mods enabled by default.

### Installation video guide

Thanks to Oflin for creating it. Click the thumbnail to watch on Youtube.

[![Watch the installation video](https://img.youtube.com/vi/uomuVmyd7d8/0.jpg)](https://www.youtube.com/watch?v=uomuVmyd7d8)

## Picture version

**Step 1**<br/>
<img width="625" height="391" alt="step1" src="https://github.com/user-attachments/assets/136209e0-051d-4e04-9d2b-b8554eea1c3e" />

**Step 2**<br/>
<img width="643" height="505" alt="step2" src="https://github.com/user-attachments/assets/4ba7165b-f202-4d03-96b7-285b8a891c94" />

**Step 3** Yes just **drag and drop** this folder. <!--fml--><br/>
<img width="771" height="371" alt="step3" src="https://github.com/user-attachments/assets/0cf147ef-ca8c-46a1-8099-4c92d011c746" />

**Step 4/5**<br/>
<img width="573" height="240" alt="step4" src="https://github.com/user-attachments/assets/271e806f-21aa-462b-a839-20250cff9ce6" />

## Troubleshooting

#### I have 0 mods in my profile!

This is almost ALWAYS caused by not closing MO2 before you do the other steps, OR, by extracting into a subfolder instead of following instructions (look at the Step 3 picture).

Make sure that:

- There is **no subfolder** in your `profiles` folder - the profile folder is called `GAMMA DX8 and DX9 - 0.9.5` and NOT anything else
<!--I swear to god I'm going to add a .txt file called "if this is in your profiles folder YOU FUCKED UP"-->

Fix it by:

- In MO2, select another profile (e.g. the default `G.A.M.M.A.` profile)
- **CLOSE MO2 COMPLETELY.**
- Do step 3 of the installation steps again, overwrite files when prompted
- Open MO2 again, select the "GAMMA DX8 and DX9 - 0.9.4" mod profile.
