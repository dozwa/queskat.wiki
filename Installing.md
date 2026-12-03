> **TL;DR**
> - Download the installer for your computer from the [Releases page](https://github.com/dozwa/queskat/releases).
> - **Mac:** open the `.dmg`, drag the app into *Applications*.
> - **Windows:** run the `-setup.exe`. Windows warns once → **More info** → **Run anyway**.
> - **Linux:** use the `.AppImage` or the `.deb`.
> - Everything for PDF and Word export is included. Nothing else to install.

## Which file do I need?

| Your computer | File | Note |
|---|---|---|
| Mac with Apple chip (M1, M2, …) | `…_aarch64.dmg` | Signed and notarised by Apple. Opens without warnings. |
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

## Updates
At start the editor looks whether a newer version is out and tells you. It reads one file on GitHub and sends nothing about you or your documents ([[Privacy|Privacy-and-what-is-sent-where]]). You can switch this off under **Settings… → About → Updates**.

When a newer version is there:
1. Click the notice, or **Check for updates…** under **Settings… → About**. On a Mac, **QuesKat → Check for Updates…** in the menu bar does the same.
2. The dialog says what is new. Click **Install and restart**.
3. A bar shows how far the download is. The editor then checks the new version's signature, installs it and starts again.

The editor installs a version only if its signature fits the key built into it. If a download breaks off, the dialog says so and the old version stays.

**Not now?** **Later** asks again at the next start. **Skip this version** stops the notice for that version; a newer one is shown again, and **Check for updates…** still finds the skipped one.

**Install and restart** saves the open document first. Your documents, logs and settings stay.

## Good to know
- **Coming from 0.2.1?** Install 0.2.2 by hand once, over the old version, as above. Your documents, logs and settings stay. From 0.2.2 on, updates come from inside the app.
- **Coming from CoWriting Editor 0.1.0?** QuesKat is installed as a new app beside it. At its first start it copies your settings and keys over; each document's `.cowriting` folder is copied to `.queskat` when you open it. Nothing old is changed, so you can remove CoWriting Editor once everything is there.
- The installer is about 80 MB, because it brings **pandoc** and **Typst** along for the export.
- Next step: [[Setting up the AI|Setting-up-the-AI]].
