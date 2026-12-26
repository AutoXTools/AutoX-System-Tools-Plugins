# AutoX System Tools Plugins

The official plugin repository for [AutoX System Tools](https://github.com/AutoXTools/AutoX-System-Tools), the plugin platform for Mazda Connect infotainment units (CMU). Part of AutoX Solutions.

> [!IMPORTANT]
> **These plugins require AutoX System Tools.** They do not work on their own. [Install AutoX System Tools](https://github.com/AutoXTools/AutoX-System-Tools/tree/Release-Branch) first, then add plugins from its **OTA Tools** screen.

> [!WARNING]
> **Use at your own risk.** Plugins change the software on your car's infotainment unit. Only install or remove them while parked, and keep the power on until it finishes.

## Requirements

- Mazda Connect software **74.00.324 or newer**
- **AutoX System Tools** installed on the unit
- Wi-Fi, a phone hotspot or a USB drive to install plugins

If your unit is bricked or stuck rebooting, start with [AutoX HolyGrail Tools](https://github.com/AutoXTools/AutoX-HolyGrail-Tools).

## Install a plugin

### Over Wi-Fi or a phone hotspot (recommended)

You don't need to download anything from this page.

1. On the unit, open **Applications → AutoX System Tools → OTA Tools**.
2. Connect to your Wi-Fi or phone hotspot in the network setup.
3. Tap a plugin to see what it does, then tap **Install**.
4. Restart the unit when you have finished, if the plugin needs it (see the tables below).

### From a USB drive

1. Download the plugin's `.zip` file from this repository. **Do not unzip it.**
2. On a FAT32 USB drive, create a folder named `autox`, and inside it a folder named `plugins`.
3. Copy the `.zip` file into `autox/plugins`:

   ```text
   USB drive
   └── autox
       └── plugins
           └── autox_disclaimer.zip
   ```

4. Plug the drive into the car, open **OTA Tools** and choose the **USB** source.
5. Tap the plugin, then tap **Install**.

## Plugins

For current version numbers, see [`catalog.json`](catalog.json).

### Core

Core plugins come with AutoX System Tools. You can update them, but not uninstall them.

| Plugin | What it does | Restart | File |
| --- | --- | --- | --- |
| **Plugin Tools (OTA)** | Installs, updates and removes plugins over Wi-Fi, a hotspot or USB. | No | [`autox_ota_handler.zip`](autox_ota_handler.zip) |
| **System Recovery Tools** | Turns off plugins step by step if the unit keeps crashing at startup, so it can boot again. | Yes | [`autox_recovery.zip`](autox_recovery.zip) |
| **Drive Tools** | Shows the space used on the unit, SD card and USB drives, and can run a read check on the internal memory. | No | [`autox_drive.zip`](autox_drive.zip) |
| **Console Log Viewer** | Lets you read and clear the AutoX plugin logs. | No | [`autox_console.zip`](autox_console.zip) |
| **Enable Wi-Fi** | Connects the unit to a Wi-Fi network or phone hotspot. | No | [`autox_wifi.zip`](autox_wifi.zip) |
| **Wi-Fi Stability** | Reduces Wi-Fi stalls caused by the unit searching for paired phones that are out of reach. | Yes | [`autox_btquiet.zip`](autox_btquiet.zip) |

### Access

| Plugin | What it does | Restart | File |
| --- | --- | --- | --- |
| **AAmod (Android Auto)** | Adds Android Auto navigation on the head-up display, and touch while the car is moving. By [Vitaliy Kurokhtin](https://github.com/VitaliyKurokhtin/oem-aa-mod). | Yes | [`autox_aamod.zip`](autox_aamod.zip) |
| **Touchscreen Access** | Keeps the touchscreen working while the car is moving. | Yes | [`autox_touchscreen.zip`](autox_touchscreen.zip) |
| **Enable SSH** | Starts an SSH server on port 36000 with root access. | No | [`autox_ssh.zip`](autox_ssh.zip) |

> [!CAUTION]
> - **AAmod and Touchscreen Access:** touch while moving is for passengers. Don't operate the screen while driving.
> - **Enable SSH:** this gives full control of the unit. Set a strong password in the System Tools **About** screen, and turn SSH off when you are not using it.

### Trim

Trim plugins turn off things you don't use.

| Plugin | What it does | Restart | File |
| --- | --- | --- | --- |
| **Zoom Zoom** | Starts up about 3 to 5 seconds faster by showing the home screen first and shortening the intro video. | Yes | [`autox_zoom.zip`](autox_zoom.zip) |
| **Remove Disclaimer** | Removes the Mazda disclaimer screen at startup. | Yes | [`autox_disclaimer.zip`](autox_disclaimer.zip) |
| **Hide Camera Warning** | Hides the warning text on the reverse camera. The camera image does not change. Always check your surroundings when reversing. | Yes | [`autox_camwarn.zip`](autox_camwarn.zip) |
| **Reduce Logging** | Lowers system logging and keeps errors. | Yes | [`autox_nolog.zip`](autox_nolog.zip) |
| **Disable Unused Fonts** | Lets you choose which fonts to stop loading, to free up memory. | Yes | [`autox_fontdiet.zip`](autox_fontdiet.zip) |
| **Disable DVD, CD & TV** | Lets you choose which of these to turn off, for hardware your car doesn't have. | Yes | [`autox_dvdcdtv.zip`](autox_dvdcdtv.zip) |
| **Disable SiriusXM** | Removes SiriusXM from the menus and stops its services. | Yes | [`autox_xm.zip`](autox_xm.zip) |
| **Disable HD Traffic App** | Removes the HD Radio Traffic Map app and stops its service. | Yes | [`autox_hdtraffic.zip`](autox_hdtraffic.zip) |
| **Disable Pandora** | Removes Pandora from the menus and stops its services. | Yes | [`autox_pandora.zip`](autox_pandora.zip) |
| **Disable Apple CarPlay** | Turns off the Apple CarPlay app. | Yes | [`autox_acp.zip`](autox_acp.zip) |
| **Remove Aha** | Removes the discontinued Aha service. | Yes | [`autox_aha.zip`](autox_aha.zip) |
| **Remove Stitcher** | Removes the discontinued Stitcher service. | Yes | [`autox_stitcher.zip`](autox_stitcher.zip) |

## Update or remove a plugin

- **Update:** open **OTA Tools** and tap any plugin that shows an update arrow.
- **Remove:** tap the trash icon on the plugin's card in the System Tools dashboard. Core plugins don't have one.

## If the unit won't start properly

System Recovery Tools counts failed startups. From the third crash in a row, it turns plugins off in stages until the unit starts again. It never deletes a plugin.

## What's in this repository

| Item | Purpose |
| --- | --- |
| `autox_*.zip` | The current release of each plugin |
| [`catalog.json`](catalog.json) | The plugin list that OTA Tools reads, with versions, sizes and checksums |
| [`archive/`](archive) | Released versions of each plugin, including older ones |

| Branch | Purpose |
| --- | --- |
| [`Release-Branch`](https://github.com/AutoXTools/AutoX-System-Tools-Plugins/tree/Release-Branch) | Released plugins. Use this one. |
| [`Prerelease-Branch`](https://github.com/AutoXTools/AutoX-System-Tools-Plugins/tree/Prerelease-Branch) | Test versions. These may be unstable. |

## AutoX Solutions

| Project | What it's for |
| --- | --- |
| [AutoX HolyGrail Tools](https://github.com/AutoXTools/AutoX-HolyGrail-Tools) | Recovering units that are bricked or stuck rebooting |
| [AutoX System Tools](https://github.com/AutoXTools/AutoX-System-Tools) | The platform that runs these plugins (required) |
| **AutoX System Tools Plugins** | The plugins (this repository) |

## Support

[Open an issue](https://github.com/AutoXTools/AutoX-System-Tools-Plugins/issues) and include:

- Your car's model and year
- The unit's software version and region
- Your AutoX System Tools version
- The plugin's name and version
- What you did, and what happened

## License and credits

Copyright © 2026 AutoX. AutoX's own plugins are covered by the [AutoX System Tools license](https://github.com/AutoXTools/AutoX-System-Tools#license).

**AAmod** is based on [oem-aa-mod](https://github.com/VitaliyKurokhtin/oem-aa-mod) by Vitaliy Kurokhtin and stays under the [GNU AGPL-3.0](https://github.com/VitaliyKurokhtin/oem-aa-mod/blob/main/LICENSE). The license and third-party notices are included in its `.zip` file.

AutoX is an independent project. It is not affiliated with or endorsed by Mazda. Mazda and Mazda Connect are trademarks of Mazda Motor Corporation.
