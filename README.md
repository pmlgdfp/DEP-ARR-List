# DEP ARR List

Departures and arrivals on the ground radar.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest) · [Manual in PDF](manual/DEP-ARR-List-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=downloads)

![DEP ARR List](images/dep-arr-list.png)

## Install and use, in short

1. Download [`DEP-ARR-List-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRARR` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **DEP / ARR List** shows the next departures with the take-off time and the next arrivals.

### What it is for

- See the order of the departures.
- Know who arrives in the next hour.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`DEP-ARR-List-Quick.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`DEP-ARR-List-Setup.exe`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List-Setup.exe) | Normal. Installer where you choose the folder. |
| [`DEP-ARR-List.zip`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`DEP-ARR-List.dll`](https://github.com/pmlgdfp/DEP-ARR-List/releases/latest/download/DEP-ARR-List.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **DEP-ARR-List-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **DEP ARR List** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **DEP-ARR-List-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **DEP-ARR-List-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **DEP-ARR-List.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way the arrival list of Ground Radar stays closed at the start.

| File | Where | What to type |
|---|---|---|
| `GRpluginSettingsLocal.txt` (Ground Radar folder) | At the bottom, for each airport | `[LPFR]` `List_Arrival=0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **DEP-ARR-List.dll**.
3. Click **DEP ARR List** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **DEP-ARR-List-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **DEP-ARR-List-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **DEP ARR List**, press **Unload** and delete the file. EuroScope goes back to what it was.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

## The window

### The DEP / ARR List

![The DEP / ARR List](images/dep-arr-list-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the list. |
| **2** | Departures. **TTOT** is the estimated take-off time. |
| **3** | Arrivals of the next 60 minutes. |
| **4** | **TOTAL** number of flights. |

## Step by step

### Opening and closing

1. Type `.LFRARR` and press <kbd>Enter</kbd>. The list appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

> [!NOTE]
> TTOT is the slot (CTOT), if there is one. If not, it is the push time plus 10 minutes; before that, EOBT plus 10 minutes.

## Commands

| Command | What it does |
|---|---|
| `.LFRARR` | Opens or closes the list. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/DEP-ARR-List/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh DEP-ARR-List
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
