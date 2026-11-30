> **TL;DR**
> - Download the installer for your computer from the [Releases page](https://github.com/dozwa/queskat/releases).
> - **Mac:** open the `.dmg`, drag the app into *Applications*.
> - **Windows:** run the `-setup.exe`. Windows warns once → **More info** → **Run anyway**.
> - **Linux:** use the `.AppImage` or the `.deb`.
> - Everything for PDF and Word export is included. Nothing else to install.

## Which file do I need?

| Your computer | File | Note |
|---|---|---|
| Mac with Apple chip (M1, M2, …) | `…_aarch64.dmg` | Signed and checked by Apple. Opens without warnings. |
| Windows 10 / 11 | `…_x64-setup.exe` | Not signed yet: Windows SmartScreen warns once. |
| Linux (Ubuntu, Debian, …) | `…_amd64.AppImage` or `…_amd64.deb` | |

> [!WARNING]
> Macs with an Intel chip are not supported yet. The Windows and Linux versions have not yet been tried on a real computer. Please [[report|Troubleshooting-and-bug-reports]] what you see.

## Step by step

### Mac
1. Download the `.dmg` file.
2. Double-click it. A window opens.
3. Drag **QuesKat** onto the **Applications** folder.
4. Start it from *Applications* or Launchpad.

### Windows
1. Download the `-setup.exe` file and double-click it.
2. If you see *"Windows protected your PC"*: click **More info**, then **Run anyway**.
3. Follow the installer.

### Linux
- **AppImage:** make it executable (right-click → *Properties* → *Allow executing*), then double-click it.
- **deb:** `sudo apt install ./QuesKat_…_amd64.deb`

## Good to know
- **Updates:** at start the editor looks whether a newer version is out and tells you (switch it off under Settings… → About). It does not install it itself yet: download the new version and install it over the old one. Your documents, logs and settings stay.
- **Coming from CoWriting Editor 0.1.0?** QuesKat is installed as a new app beside it. At its first start it copies your settings and keys over; each document's `.cowriting` folder is copied to `.queskat` when you open it. Nothing old is changed, so you can remove CoWriting Editor once everything is there.
- The installer is about 80 MB, because it brings **pandoc** and **Typst** along for the export.
- Next step: [[Setting up the AI|Setting-up-the-AI]].
