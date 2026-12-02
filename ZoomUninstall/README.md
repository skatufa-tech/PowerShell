# Zoom Uninstall Utility for Intune and SCCM (CleanZoom)

This folder contains the Win32 package and custom PowerShell detection script used to silently remove both per-user (`AppData\Roaming\Zoom\bin`) and machine-wide (`C:\Program Files\Zoom\bin`) Zoom desktop installations on Windows 10 and Windows 11 endpoints.

For the full deployment screenshots, Before and After verification, and troubleshooting matrix, follow the [full TechEUC Intune and SCCM walkthrough](https://techeuc.com/uninstall-zoom-using-intune/).

## Files in This Folder

* `CleanZoom.intunewin` contains the packaged Microsoft Win32 content file built from Zoom's official `CleanZoom.exe` utility (`https://assets.zoom.us/docs/msi-templates/CleanZoom.zip`).
* `ZoomUninstallDetection.ps1` scans every user profile under `C:\Users\` (excluding `Public`) along with `C:\Program Files\Zoom\bin` to confirm whether any Zoom binaries remain on the workstation.

## How Detection Logic Works

Because this deployment runs `CleanZoom.exe /silent` as the **Install** action in Microsoft Intune or Configuration Manager, the PowerShell detection script uses inverted exit logic:

1. If `Zoom\bin` exists in any user profile's `AppData\Roaming` directory or inside `C:\Program Files\Zoom\bin`, the script exits with code `1`. Intune and SCCM treat exit code `1` as "not yet cleaned" and execute `CleanZoom.exe /silent`.
2. When no Zoom directories remain, the script prints `Not Detected Zoom on any User's PC` to `STDOUT` and exits with code `0`, reporting the device as clean and compliant.

## Quick Deployment Parameters

* Set the Intune Win32 Install command (or SCCM Script Installer Installation program) to `CleanZoom.exe /silent`.
* Configure Install behavior to `System` so CleanZoom has permissions across all user profiles and machine registry hives.
* Set **Run script as 32-bit process on 64-bit clients** to `No`.
* Add `/keep_outlook_plugin` after `/silent` if users need to keep the Zoom Plugin for Microsoft Outlook installed.

## Credits and Additional Guides

Published and maintained by Atoofa Shaikh at [TechEUC](https://techeuc.com/). If you manage hybrid environments transitioning workloads to cloud management, see our [SCCM vs Intune architecture comparison](https://techeuc.com/sccm-vs-intune/).
