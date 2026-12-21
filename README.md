# DeskSnap Free: one-click Desktop cleanup for Windows 11

**Get DeskSnap Labs from the Microsoft Store:** https://apps.microsoft.com/detail/9n2jtzwl06qj

**Launch sale:** one purchase unlocks Pro in all four tools (DeskSnap, Bulk Renamer, Big & Old Files and Photo Sorter) for $19.99 through December 28, then $24.99.

[![Watch the DeskSnap demo on YouTube](https://img.youtube.com/vi/f_x3Mpf8nWM/maxresdefault.jpg)](https://youtu.be/f_x3Mpf8nWM)

**Watch the demo:** https://youtu.be/f_x3Mpf8nWM (the video shows the full Pro version; the free version cleans your Desktop only)

DeskSnap is a small (about 14 MB download) portable Windows 11 app that sorts a messy Desktop into tidy folders, snaps leftover icons into neat columns, and lets you undo everything with one click. It works offline, with no account and no time limit.

## Download

Official website and downloads: **https://desksnaplabs.com**

**[Get the latest release](../../releases/latest)** and download `DeskSnap-Free-Windows_V1.3.zip`. Extract the whole zip anywhere, open the `DeskSnap-Free` folder and double-click `DeskSnap-Free.exe`. Keep the folder together (the program needs the files next to it). There is no installer.

Requirements: Windows 11 (64-bit). Tested on Windows 11.

> **Windows SmartScreen:** DeskSnap is an independent app and is not signed with a paid corporate certificate, so Windows may show "Windows protected your PC" the first time. Click **More info**, then **Run anyway**. You only need to do this once.
>
> **Antivirus:** DeskSnap is a small Python program packaged into a folder. New, unsigned programs are sometimes flagged by one or two antivirus engines by mistake. You can check the exact program file yourself: its SHA-256 is `042cceb80a2d9a2379749c49f25fefcc39321408f78645bf21404f6949718e6f` and its [VirusTotal report](https://www.virustotal.com/gui/file/042cceb80a2d9a2379749c49f25fefcc39321408f78645bf21404f6949718e6f) is public. DeskSnap works offline and is not code-signed yet.

Each release includes a `SHA256SUMS.txt` file so you can verify your download.

## What you get for free

- **Clean Now:** sorts loose Desktop files into Images, Documents, Installers, Archives, Media, Code & Data and Other.
- **Preview Changes:** see exactly where every file will go before anything moves.
- **Undo Last Clean:** puts every file back where it was. DeskSnap remembers your 25 most recent cleanups, so you can reverse them one after another.
- **Tidy Icons Now:** snaps the remaining Desktop icons into neat, evenly spaced columns.
- **OneDrive-aware:** finds your Desktop even when OneDrive has moved it.
- Dark, Light and System themes.

## Free vs. Pro

| | **Free** (this download) | **Pro** ($9.99, one-time) |
|---|---|---|
| Clean your Desktop | Yes | Yes |
| Preview, Undo, Tidy Icons | Yes | Yes |
| Downloads, any folder, external and USB drives | No | Yes |
| Auto-Watch (sorts new files automatically) | No | Yes |
| Optional local AI renaming (needs the free Ollama app) | No | Yes |

In the free app the Pro features are visible but greyed out and marked **(Pro)**. There is one "Upgrade to Pro" button. There are no pop-ups at startup, and the app only opens a web page if you click that button and choose Yes.

**[Get DeskSnap Pro on Gumroad](https://shannonwave650.gumroad.com/l/desksnap)** (one-time payment, no subscription)

## Screenshots

![Main window](images/01-main-window.png)
![Preview Changes](images/02-preview-changes.png)
![Settings: Pro features greyed out](images/03-settings.png)
![The upgrade message](images/04-upgrade-message.png)

## Safe with your files

- Never overwrites: duplicate names are numbered, for example `report (1).pdf`.
- Leaves desktop shortcuts (`.lnk`, `.url`) alone by default.
- Skips hidden and system files, `desktop.ini`, Office lock files and downloads still in progress.
- Only sorts loose files in the folder; it never enters or rearranges your existing subfolders.
- Refuses Windows system locations such as `C:\Windows`, Program Files, ProgramData and drive roots.

## Privacy

No spyware, no telemetry, no accounts. The app works fully offline. Settings and undo history are stored on your own PC in `%LOCALAPPDATA%\DesktopOrganizer\`.

## Also on

- Website, guides and support: https://desksnaplabs.com
- itch.io: https://shannonwp.itch.io/desksnap
- Pro on Gumroad: https://shannonwave650.gumroad.com/l/desksnap

## License

See [LICENSE.txt](LICENSE.txt). This repository holds the free download and its documentation only; it does not contain the source code.
