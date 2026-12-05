# RE4 Classic Modern Controls

Modern controls for the original **Resident Evil 4 (2005)** on Steam. Leon moves where you push the stick, the right stick looks around, and the buttons follow the chart below.

<table>
<tr>
<td width="50%" align="center">

**Tuned kernel**
<video src="https://github.com/user-attachments/assets/2660fc79-f84a-4494-ad18-84ebd0a590af" width="100%" controls muted></video>

</td>
<td width="50%" align="center">

**Default Armbian config**
<video src="https://github.com/user-attachments/assets/942f385c-d7fe-47e9-8b7f-d8fd726c55d5" width="100%" controls muted></video>

</td>
</tr>
</table>

An Xbox controller (or any pad that Steam Input presents as one) is required. Keyboard and mouse are unchanged.

**Use controller Type I in the game.** Type II and Type III can press the wrong buttons, so this build is not meant for them. In the game: **Options → Controller → Type I** (configuration type 1). Leave `[Buttons] GameType` at `1` in `RE4ModernControls.ini` if you edit that file.

![Controller layout](controls.png)

## Install

The mod is one file, `xinput1_3.dll`. It has to sit **next to `bio4.exe`**, inside the game's `Bin32` folder. Quit the game completely before you copy it. The game only loads the DLL when the process starts.

1. In Steam, right-click **Resident Evil 4** → **Manage** → **Browse local files**.
2. Open the **`Bin32`** folder. `bio4.exe` is in there.
3. Copy `xinput1_3.dll` into that folder, replacing an older copy of the same file if there is one.

Typical locations, if you prefer to open the folder yourself:

| System | Folder |
|---|---|
| Windows | `C:\Program Files (x86)\Steam\steamapps\common\Resident Evil 4\Bin32\` |
| Linux | `~/.local/share/Steam/steamapps/common/Resident Evil 4/Bin32/` |
| Steam Deck | `/home/deck/.local/share/Steam/steamapps/common/Resident Evil 4/Bin32/` |
| Another Steam library | `<that library>/steamapps/common/Resident Evil 4/Bin32/` |

Do not put the DLL in the game's root folder, and do not rename it. On the next launch the game creates `RE4ModernControls.ini` beside it. You can leave that file alone.

To remove the mod, delete `Bin32/xinput1_3.dll` (and `RE4ModernControls.ini` if you do not want the settings kept). On Linux or Steam Deck, also remove the launch option below.

### Linux and Steam Deck

Proton will ignore the DLL and use its own `xinput1_3` unless you tell it to load the native one first. In Steam, open **Resident Evil 4 → Properties → General → Launch Options** and set:

```
WINEDLLOVERRIDES="xinput1_3=n,b" %command%
```

`n,b` means native, then builtin: the `xinput1_3.dll` in `Bin32` loads, and Proton's own library is the fallback. This is the same on a desktop Linux install and on a Steam Deck (Gaming Mode or Desktop Mode).

If [re4_tweaks](https://github.com/nipkownix/re4_tweaks) is installed as well (`dinput8.dll` in `Bin32`), use both overrides:

```
WINEDLLOVERRIDES="dinput8,xinput1_3=n,b" %command%
```

Then start the game from Steam and set the controller to **Type I**.

## Controls

The picture above is the layout. In short, on an Xbox pad:

| Button | What it does |
|---|---|
| Left stick | Move. Leon runs. Hold **B** to walk. |
| Right stick | Turn the camera. While a weapon is ready, this stick aims. |
| **LT** | Hold the weapon (aim). The camera moves in over the shoulder. |
| **LT + RT** | Shoot. |
| **RT** | Attack. With the knife ready, this swings it. |
| **LB + RT** | Use the knife. |
| **A** | Reload. **LT + A** reloads while aiming. Reloading without aiming keeps the camera where it is. |
| **X** | Action: doors, levers, items on the floor, kicks. The on-screen prompt shows this button. |
| **Y** | Status (inventory). |
| **B** | Hold to walk instead of run. In menus, cancel. |
| **RB** | Order Ashley (wait / follow). |
| D-pad | Change weapon. |
| **Start** | Show the map. |
| **Back** | Options, and skip a cutscene. |
| In menus | **X** or **A** confirm, **B** cancels. Menus keep the game's own buttons. |

Aiming stays on the right stick. On a rifle scope, the left stick's vertical axis zooms. On the lake, the harpoon pointer moves with the right stick.

Quick-time events complete on their own (`AutoQTE=0` in the ini turns that off; restart the game after changing it). Everyday pickups (ammo, herbs, grenades, eggs, fish, small treasures, money) are taken with **X** without the "will you take it?" screen. Weapons, key items and the larger treasures still use that screen.

Open either file on GitHub to play it.

## Credits

Part of this mod comes from [RE4 UHD Modern Controls](https://github.com/TuxLux40/re4uhd-modern-controls).
