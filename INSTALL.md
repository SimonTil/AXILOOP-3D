# Installing AXILOOP-3D

Download the file for your computer from the **Assets** list of the latest release on the [Releases page](https://github.com/SimonTil/AXILOOP-3D/releases/latest).

| Computer | File |
|---|---|
| Windows (64-bit) | `AXILOOP-3D_Windows_Installer_V<version>_x64.exe` |
| Mac (Apple silicon and Intel) | `AXILOOP-3D_Mac_universal_V<version>.dmg` |
| Linux (64-bit Intel/AMD) | `AXILOOP-3D_Linux_V<version>.AppImage` |

AXILOOP-3D is a separate program: you can install it next to OrcaSlicer, and the two don't share settings. You can import your own OrcaSlicer profiles in AXILOOP-3D, but nothing is taken over automatically.

## Windows

1. Double-click the downloaded installer and follow the steps.
2. Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**. The warning appears because the installer isn't signed with a certificate yet.
3. Start AXILOOP-3D from the Start menu.

**"Smart App Control blocked an app that may be unsafe"** (no "Run anyway" button): Smart App Control only runs signed programs. Until AXILOOP-3D is signed, the only way is to turn it off: **Windows Security → App & browser control → Smart App Control settings → Off**. You can turn it back on later, but it will then block AXILOOP-3D again.

**Updating:** run the new installer; your settings are kept.
**Removing:** Settings → Apps → Installed apps → AXILOOP-3D → Uninstall. Your settings stay in `%APPDATA%\AXILOOP-3D`; delete that folder too if you want to remove everything.

## Mac

1. Double-click the downloaded `.dmg` file.
2. Drag **AXILOOP-3D** to the **Applications** folder.
3. Start AXILOOP-3D from Applications or Launchpad.

The app is signed and checked by Apple, so macOS doesn't show a warning.

**Updating:** drag the new version to Applications and choose **Replace**; your settings are kept.
**Removing:** drag AXILOOP-3D from Applications to the Bin.

## Linux

On Linux, AXILOOP-3D is an **AppImage**: a single file that contains the whole program. There is nothing to install: you start the file itself.

1. **Put the file in a fixed place**, for example a folder called `Applications` in your home folder. The menu entry (step 4) points to the place where you start it, so don't start it from a USB stick or the Downloads folder if you plan to delete it there.
2. **Allow the file to run.** In the file manager: right-click the file → **Properties** → turn on **Executable as Program** (or **Allow executing file as program**). Or in a terminal:
   ```
   chmod +x ~/Applications/AXILOOP-3D_Linux_V*.AppImage
   ```
3. **Start it** by double-clicking the file, or in a terminal:
   ```
   ~/Applications/AXILOOP-3D_Linux_V*.AppImage
   ```
4. At the first start, AXILOOP-3D adds itself to the **applications menu** with its icon. From then on you can start it from the menu, and pin it to the dock or taskbar.

**Missing system libraries:** AXILOOP-3D uses your system's graphics libraries and web view (WebKitGTK), because these must match your graphics drivers. If one of them is missing, AXILOOP-3D asks whether it may install it. Click **Yes** (or type `y` in the terminal) and enter your password; this needs an internet connection. This works on Ubuntu, Linux Mint, Pop!_OS, Debian, Fedora, Arch and openSUSE. On other systems, the message lists the missing libraries: install the packages of your distribution that provide them.

**"AppImages require FUSE to run":** install FUSE with your package manager, for example `sudo apt install fuse3` on Ubuntu or Debian, and start AXILOOP-3D again.

**Updating:** download the new AppImage, put it in the same folder, allow it to run (step 2) and start it once. The menu entry then points to the new version, and you can delete the old file. Your settings are kept.

**Removing:** delete the AppImage file; the menu entry disappears with it. To remove everything, also delete these folders and files (some may not exist):
```
rm -rf ~/.config/AXILOOP-3D ~/.cache/AXILOOP-3D ~/.local/share/AXILOOP-3D ~/.cache/orca-slicer ~/.local/share/orca-slicer
rm -f ~/.local/share/applications/com.axiloop3d.AXILOOP3D.desktop ~/.local/share/icons/hicolor/192x192/apps/com.axiloop3d.AXILOOP3D.png
```

## First start

The setup wizard asks which printer you have. Axiloop's printers are at the top; all other brands are under **Other printers**. The filaments for your printer are selected for you.

Something not working? Report it on the [Issues page](https://github.com/SimonTil/AXILOOP-3D/issues).
