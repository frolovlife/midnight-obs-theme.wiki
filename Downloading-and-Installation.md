## 📥 Downloading

To begin installing Midnight theme, first download & extract `.zip` archive with theme pack from **[Latest release](https://github.com/frolovlife/midnight-obs-theme/releases/latest)**.

## 💫 Automatic Installation

> [!IMPORTANT]
> For portable OBS Studio, only manual installation is available. For details, see the **[Manual Installation](#-manual-installation)** section.

### Windows

1. Extract the archive and run `Install_Windows.cmd` file.
2. Restart OBS Studio, then open OBS Studio settings and set the Midnight theme.

### macOS + Linux

1. Extract the archive and run `Install_UNIX.sh` file.
2. Restart OBS Studio, then open OBS Studio settings and set the Midnight theme.

## 💾 Manual Installation

1. Extract the archive.
2. In a separate window, open the OBS Studio theme directory for you operating system:
    - **Windows**: `%AppData%\obs-studio\themes\`\
      *(You can do this by using `Win` + `R`)*

    - **macOS**: `~/Library/Application Support/obs-studio/themes/`\
      *(You can do this in Finder with `Cmd` + `Shift` + `G`)*

    - **Linux**: `$HOME/.config/obs-studio/themes/`

    - **Portable OBS Studio**: `_OBS_PORTABLE_DIRECTORY_\data\obs-studio\themes\`

3. Copy `.obt` and `.ovt` files and `HollowDark` directory from extracted archive into the `themes` directory from step 2.

    List of files and folders to be copied:
    - `HollowDark\` — directory
    - `Midnight.obt` — file
    - `Midnight_Blue.ovt` — file
    - `Midnight_Orange.ovt` — file
    - `Midnight_Pink.ovt` — file
    - `Midnight_Purple.ovt` — file
    - `Midnight_Red.ovt` — file

4. Restart OBS Studio, then open OBS Studio settings and set the Midnight theme.

## 🗑 Uninstallation

1. Close OBS Studio.
2. Open the OBS Studio theme directory for you operating system:
    - **Windows**: `%AppData%\obs-studio\themes\`\
      *(You can do this by using `Win` + `R`)*

    - **macOS**: `~/Library/Application Support/obs-studio/themes/`\
      *(You can do this in Finder with `Cmd` + `Shift` + `G`)*

    - **Linux**: `$HOME/.config/obs-studio/themes/`

    - **Portable OBS Studio**: `_OBS_PORTABLE_DIRECTORY_\data\obs-studio\themes\`

3. Remove this directory and files from `themes` directory:
    - `HollowDark\` — directory
    - `Midnight.obt` — file
    - `Midnight_Blue.ovt` — file
    - `Midnight_Orange.ovt` — file
    - `Midnight_Pink.ovt` — file
    - `Midnight_Purple.ovt` — file
    - `Midnight_Red.ovt` — file
    - `Install_Windows.cmd` — file *(if it's present)*
    - `Install_UNIX.sh` — file *(if it's present)*

4. Start OBS Studio, then open OBS Studio settings and set an another theme.
