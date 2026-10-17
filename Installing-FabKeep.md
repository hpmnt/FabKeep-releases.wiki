# Installing FabKeep

## Requirements

- **Windows 10 or Windows 11, 64-bit**
- About **400 MB** of disk space, plus room for preview pictures (roughly 50 KB per file in your library)
- A graphics card is recommended for the 3D preview, but not required — on a PC without graphics acceleration FabKeep switches to a lighter drawing mode automatically
- Optional: a slicer (Bambu Studio, OrcaSlicer, PrusaSlicer, Cura …) and your other maker programs, so FabKeep can open files in them

## Download and install

1. Go to the **[latest release](https://github.com/hpmnt/FabKeep-releases/releases/latest)** and, under **Assets**, download `FabKeep-Setup-<version>.exe`.
   (You don't need the `.blockmap` or `latest.yml` files — they are used by FabKeep's automatic updates.)
2. Run the installer. Read and accept the license agreement, and choose where to install FabKeep (it installs for your Windows user only, no administrator rights needed).
3. FabKeep starts when the installer finishes, with a desktop and Start-menu shortcut.

> **Windows SmartScreen:** if Windows shows *"Windows protected your PC"*, the installer is simply new and not yet widely downloaded. Click **More info → Run anyway** to continue — but only for an installer you downloaded from the official [Releases page](https://github.com/hpmnt/FabKeep-releases/releases).

The first time FabKeep starts, a short setup walks you through the basics — see [Getting started](Getting-Started).

## Updates

FabKeep updates itself:

- It checks for a new version **when it starts**, then **every hour while it's open** and when your PC wakes from sleep (you can change how often in **Settings › General**).
- A new version downloads in the background. When it's ready, a window counts down **10 seconds**, then FabKeep saves your library, closes, installs the update without any installer screens, and **opens again by itself**.
- Choose **Later** to keep working — the update then installs the next time you close FabKeep. While AI sorting or a 3D design is running, the countdown waits for it to finish.
- **Check now** in **Settings › General** checks immediately.
- After an update, **What's new** shows what changed since the version you had. Click the version number at the bottom right to see it again.

## Where FabKeep keeps its data

Your library (categories, tags, notes, what you made, machines, orders, materials and settings) and the preview pictures are kept in:

```
%APPDATA%\FabKeep
```

**Settings › Library** shows the exact folder. Your model files themselves stay where they are — FabKeep only refers to them.

To move FabKeep to another PC, or to keep a backup, use **Settings › Backup**. **Automatic backups** save one every day, week or month into a folder you choose — pick one in OneDrive or on another drive so it survives a broken PC. A backup holds your settings, categories, machines, folders, the data of every file (categories, tags, notes, what you made, print costs, designers and licenses), your orders and materials, and optionally the preview pictures. Passwords, API keys and printer access codes are never written to a backup.

## Uninstalling

Open Windows **Settings › Apps › Installed apps**, find **FabKeep**, and choose **Uninstall**.

Uninstalling removes the program but **keeps your library data** in `%APPDATA%\FabKeep`, so a reinstall picks up where you left off. To remove everything, delete that folder after uninstalling. Your model files are never touched.
