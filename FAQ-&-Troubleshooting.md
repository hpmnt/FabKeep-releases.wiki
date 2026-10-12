# FAQ and troubleshooting

## Questions

**Is FabKeep free?**
Yes. FabKeep is free, closed-source software, provided under its End User License Agreement.

**Does FabKeep change, move or delete my files?**
No. It only reads them. Removing a file or folder from FabKeep only removes it from the library.

**Does it upload anything?**
No. FabKeep has no server of its own. Information only leaves your PC if you choose a cloud AI for the [optional AI features](Optional-AI-Features), when you send a bug report by email yourself, and when FabKeep checks GitHub for updates.

**Do I need an AI or an internet connection?**
No. Everything except updates and cloud AI works offline, and the AI features are optional.

**Is there a Mac or Linux version?**
Not at the moment — FabKeep is for Windows 10 and 11 (64-bit).

**How do I move FabKeep to a new PC?**
Use **Settings › Export & import (backup)** on the old PC and import the file on the new one. If your folders are in different places there, FabKeep asks where they are now.

## Troubleshooting

**A file I just saved doesn't show up**
Check that its folder is in the sidebar, that watching is on, and that the folder collects that kind of file (folder options — pictures and PDFs, for example, are only collected where *Images & PDF* is ticked). Hover over the folder and click **Rescan** to look again.

**A tile shows a grey cube instead of a picture**
The preview couldn't be made — usually the file is damaged or extremely large. Right-click → **Regenerate preview**. If the file opens fine in its program, re-saving it there usually fixes it.

**"This file crashed the 3D preview before"**
FabKeep recovered from a file that made the preview stop working and won't open it automatically again. Select it and click **Try anyway** to retry.

**"No slicer was found" when I double-click**
Open **Settings › Programs**, click **Browse…** next to your slicer and choose its program file (e.g. `C:\Program Files\Bambu Studio\bambu-studio.exe`).

**The 3D preview says "Too large" but the model prints fine**
Check which printer is selected in the build-plate menu under the preview. For a multi-plate project, the message names the plate that doesn't fit.

**The 3D preview is slow on my computer**
Try **Settings › Library › 3D preview quality › Fast**. FabKeep already draws fewer pixels while you turn a heavy model, and switches to Fast automatically on PCs without graphics acceleration.

**The categories of a file disappeared after I moved it**
A moved or renamed file counts as a new file. The built-in guide (F1 → *Moved, renamed and deleted files*) explains how FabKeep handles this.

**"Library restored from its backup"**
FabKeep keeps a backup of its library file. If the library was damaged (e.g. by a power cut), it uses the backup and tells you. Your model files are never affected.

**AI sorting can't reach the local AI server**
Make sure LM Studio (or Ollama) is running with its server started (LM Studio: *Developer* tab → *Start server*), and that the address in **Settings › AI assistant** matches, then click **Test**.

**An update doesn't arrive**
Make sure **Check for updates** is on in **Settings › Updates**, and click **Check now** — the message there says what's wrong if a check fails.

Still stuck? Report it — see [Feedback and Security](Feedback-and-Security). The built-in guide (**F1**) has more troubleshooting topics.