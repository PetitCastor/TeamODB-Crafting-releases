# TeamODB Crafting releases

This public repository holds the downloads of TeamODB Crafting, a crafting control panel for Star Citizen on your desktop. The app also looks here for its new versions. It holds no source: every release is built and published from a private repository.

- **See your blueprints.** The app reads your game logs when it opens and lists the blueprints you received.
- **Plan your crafts.** See the materials, the craft time and the stats of each item, based on the quality of your materials.

## Download

Get the latest version from the [Releases](https://github.com/PetitCastor/TeamODB-Crafting-releases/releases/latest) page:

| File | What it is |
|---|---|
| `TeamODB.Crafting.exe` | The app for Windows 10 and 11, 64-bit |
| `TeamODB.Crafting-linux-x64.tar.gz` | The app for Linux, 64-bit. Extract it first. |
| `TeamODB.Crafting.Guide.v2.0.pdf` | The crafting guide. On Windows, put it next to the app before the first start to open it from there. The Linux file already contains it. |

Open the app. It installs itself in your user folder, without administrator rights, and adds itself to the Start menu (the application menu on Linux). You can then delete the download.

The app is not signed, so Windows may show a warning. GitHub shows the SHA-256 of each file on the release page. To compare it with your download, run this in PowerShell:

```powershell
(Get-FileHash .\TeamODB.Crafting.exe -Algorithm SHA256).Hash.ToLower()
```

## New versions

The app offers a newer version when there is one. Nothing is downloaded before you click **Update and restart**. It only looks for new versions if you allow it to use the websites.

Versions up to 0.8.10 cannot do this. Download the latest version once by hand.

## Your files

The app and everything it saves are in one folder:

- **Windows:** `%LOCALAPPDATA%\TeamODB\Crafting`
- **Linux:** `~/.local/share/TeamODB/Crafting`

To uninstall, delete that folder and the **TeamODB Crafting** menu entry. This also deletes your profile.

---

Free and unofficial. Not affiliated with Cloud Imperium Games.
