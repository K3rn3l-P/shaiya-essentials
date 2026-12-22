# Shaiya Essentials

A client-side DLL with modifications for the Shaiya 6.4 PT client 182, for people who run or study a Shaiya server.

- Fork of [Spelunkern/shaiya-essentials](https://github.com/Spelunkern/shaiya-essentials) by Spelunkern (itself archived). This fork adds image titles, animated name colours, keyboard shortcuts for NPC windows and a process check.
- Status: archived, no further changes planned. Dormant since August 2025.

## What this fork adds

### Titles and names

- Image titles above characters: an animated one for admins, a VIP one and nine kill ranks (`sdev/src/title.cpp`, `sdev/include/shaiya/include/gif_animator.h`).
- The cloak title text is removed when the cloak no longer gives a title (`sdev/src/title.cpp`).
- Admin names cycle through colours, and so do names of players whose helmet has `range` 1. Players with no matching helmet colour get a white name (`sdev/src/name_color.cpp`).

### Game interface

- `Ctrl` shortcuts that open NPC windows and fade the buff icons (`sdev/src/buff_transpatency.cpp`).
- A separate colour for each of the six stat values (`sdev/src/StatsColor.cpp`).
- The game window title shows `Shaiya Duff` and the character name, refreshed every 3 seconds (`sdev/include/shaiya/src/CWindow.cpp`).

### Other client patches

- A changed boundary comparison at `0x4C42BF`, in the file named for the recreation viewer (`sdev/src/RecreationViewer.cpp`).
- A check at `0x4E5876` that returns true when the player's `authStatus` (the byte at `0x90D1D4`) is 1, 2 or 3. The file name refers to mob and NPC IDs (`sdev/src/IDmobnpc.cpp`).

### Process check

- The game shows a "Security violation" message and closes about half a second later when it finds a listed cheat tool, debugger, virtual machine or sandbox process, or a loaded module with a listed name (`sdev/src/dllmain.cpp`).
- File checksum and debugger checks are written in the same file but never called, so they do nothing.

## Requirements

- Windows 10
- Visual Studio 2022 (toolset `v143`, C++23 through `stdcpplatest`)
- DirectX SDK (June 2010), found through `DXSDK_DIR`
- The Shaiya 6.4 PT client 182, x86: the DLL uses fixed addresses

## Installation

1. Clone this repository and [UltimateAntiCheat](https://github.com/K3rn3l-P/UltimateAntiCheat) into the same folder:

   ```sh
   git clone https://github.com/K3rn3l-P/shaiya-essentials.git
   git clone https://github.com/K3rn3l-P/UltimateAntiCheat.git
   ```

2. Check that `UltimateAntiCheat/Common/sha256_hashes.hpp` exists and defines `expectedX32Sha256` and `expectedUpdaterSha256`. `sdev/src/dllmain.cpp` does not compile without it.
3. Open `sdev.sln` and remove or replace the post-build event of the `sdev` project (see below).
4. Build `Release` for `x86`. The result is `Release\duff.dll`. A `Debug` build is named `sdev.dll`.

These steps only build the DLL. Loading it into the client is not described here.

## Before you use it

- The `Release` post-build event in `sdev/sdev.vcxproj` runs a `sha256_hashes.ps1` script from a folder on the author's computer. The script is not part of this repository.
- The process check matches parts of names: `ida`, for example, also matches any process or module whose name contains those letters.
- The virtual machine and sandbox names are compared case-sensitively.
- The title images are loaded from `data/interface/title` in the client: `admin.tga`, `admin0.tga` to `admin19.tga`, `vip.tga`, `kill.tga` and `kill1.tga` to `kill8.tga`, loaded at 220 × 64.
- The title hook reloads these images every time it runs.

## Usage

### Keyboard shortcuts

The keys are read inside the buff drawing hook. Pressing the shortcut of the open window again closes it. While another window is open, a shortcut only shows a chat message.

| Keys | Action |
| --- | --- |
| `Ctrl+0` | Switch semi-transparent buff icons on or off |
| `Ctrl+1` | Merchant window (NPC 437) |
| `Ctrl+2` | Recreation window |
| `Ctrl+3` | Blacksmith window |
| `Ctrl+4` | Bank teller window |
| `Ctrl+5` | Guild master window |
| `Ctrl+6` | Veteran reward manager (sends packet `0x218`) |

### Title images

The first matching row decides the image. The cloak title text is drawn separately.

| Character | Image |
| --- | --- |
| Admin | `admin0.tga` to `admin19.tga`, 100 ms per frame |
| Any other character, while your own points are 2000 or more | `vip.tga` |
| 7,000,000 kills or more | `kill.tga` |
| 6,500,000, 6,000,000, 5,500,000 or 5,000,000 or more | `kill1.tga` to `kill4.tga` |
| 4,000,000, 3,000,000 or 2,000,000 or more | `kill5.tga` to `kill7.tga` |
| More than 1,000,000 | `kill8.tga` |

## Branches

| Branch | Content | Use it |
| --- | --- | --- |
| `mie-modifiche-v2` | The features described here | Yes, it is the default |
| `mie-modifiche` | Different versions of these files, plus `AntiCheatEnhanced.cpp` and `dllmain-CalcolaSHA256.ps1` | Only for reference |
| `Backup-Modifiche` | Different versions of these files, plus the same two files | Only for reference |

`mie-modifiche` and `Backup-Modifiche` hold exactly the same files.

## Works with

An arrow shows what one project gives to another.

```mermaid
flowchart TD
    r_shaiya_essentials["<b>shaiya-essentials</b><br/>client DLL"]
    r_shaiya_updater["<b>shaiya-updater</b><br/>updater"]
    r_UltimateAntiCheat["<b>UltimateAntiCheat</b><br/>anti-cheat"]
    r_shaiya_essentials <-->|"client DLL<br/>file hash list"| r_UltimateAntiCheat
    r_shaiya_essentials <-->|"client DLL<br/>updater program"| r_shaiya_updater
    r_shaiya_updater -->|"updater DLL<br/>command-line tool"| r_UltimateAntiCheat
    style r_shaiya_essentials stroke-width:4px
```

- [UltimateAntiCheat](https://github.com/K3rn3l-P/UltimateAntiCheat): this project needs its `sha256_hashes.hpp` to compile, and its `Network/NetClient.cpp` names the `duff.dll` built here.
- [shaiya-updater](https://github.com/K3rn3l-P/shaiya-updater): its `Updater.Tool/Services/PatchBuilder.cs` names `duff.dll`, and `sdev/src/dllmain.cpp` names its `Updater.exe` in the unused checksum check.

## Credits

- [Spelunkern/shaiya-essentials](https://github.com/Spelunkern/shaiya-essentials): the base client library, its hooks and build setup, shared as-is by the author with no licence attached.
