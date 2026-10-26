# FAQ and troubleshooting

## Questions

**Is FabKeep free?**
Yes. FabKeep is free, closed-source software, provided under its End User License Agreement.

**Can I share FabKeep with friends?**
Yes. Share the link to the [latest release](https://github.com/hpmnt/FabKeep-releases/releases/latest), or the original installer. FabKeep is © 2026 FabKeep, all rights reserved: its license agreement doesn't allow selling it or passing on changed copies. The full agreement is shown when you install, and in **Settings › About**.

**Does FabKeep change, move or delete my files?**
No. It only reads them. Removing a file or folder from FabKeep only removes it from the library. The one exception is the optional **Downloads inbox** (off until you switch it on), which moves new downloads from your Downloads folder into the library folder you choose.

**Where do I see what changed in an update?**
After an update, FabKeep shows **What's new** by itself. Click the version number at the bottom right of the window (or **Settings › General › What's new**) to read it again. The full history is on the [Release history](Release-History) page.

**Can FabKeep keep track of what I sell and the filament I have?**
Yes: **Workshop › Orders** and **Workshop › Materials**. See [Workshop](Workshop).

**Does it upload anything?**
No. FabKeep has no server of its own. Information only leaves your PC if you choose a cloud AI for the [optional AI features](Optional-AI-Features), when you send a bug report by email yourself, and when FabKeep checks GitHub for updates.

**Do I need an AI or an internet connection?**
No. Everything except updates and cloud AI works offline, and the AI features are optional.

**Is there a Mac or Linux version?**
Not at the moment — FabKeep is for Windows 10 and 11 (64-bit).

**Does FabKeep work out sales tax and Etsy fees?**
Yes — see [Costs and Selling](Costs-and-Selling). In the US, enter your ZIP code once: in the states that publish free official rate files (Oklahoma, Kansas, Ohio, Washington …) the state, county and city rates are filled in and kept up to date automatically; in other states you add the local rates yourself.

**Can FabKeep tell me whether I may sell prints of a model?**
It keeps each file's designer and license, and shows whether commercial use is allowed. FabKeep finds it by itself where it can: in MakerWorld 3MF files, and in the notes that come with downloads, such as Thingiverse's LICENSE.txt / README.txt, Creative Commons notices and shop "personal use" licenses, whether next to the file or inside its zip. To look again, click **Find** under **Designer & license**, or **Find designers & licenses** in **Filters** for the whole library. Anything it can't find, you set under **Designer & license** in the details panel (or for many files at once); FabKeep never changes what you entered yourself. Always check the designer's own terms.

**How do I move FabKeep to a new PC?**
Use **Settings › Backup** on the old PC and import the file on the new one. If your folders are in different places there, FabKeep asks where they are now.

### Can FabKeep bring in my Etsy orders?

Yes, both current and older ones. Download your orders from Etsy (**Shop Manager › Settings › Options › Download Data**, both **Orders** and **Order Items**), then click **Import from Etsy…** on FabKeep's Orders page. You don't need an Etsy login or connection, and importing again skips orders already there. See [Import from Etsy](Workshop#import-from-etsy).

### Does FabKeep check downloaded zips for viruses?

Yes, before unpacking. With Microsoft Defender, FabKeep has it scan the zip and everything inside; if it finds a threat, the zip isn't unpacked. With another antivirus, such as Sophos, Norton or Bitdefender, that antivirus checks each file as it's unpacked, and FabKeep lists any it blocks. If no antivirus is running, FabKeep warns you and asks first. Programs and scripts in a zip are left out. See [Zip safety](Supported-Files-and-Programs#zip-safety).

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
Make sure LM Studio (or Ollama) is running with its server started (LM Studio: *Developer* tab → *Start server*), and that the address in **Settings › AI features** matches, then click **Test**.

**FabKeep closed for an update and didn't come back**
Restart your PC, then open FabKeep — it finishes the update. (Before version 0.1.68, the installer could wait for ever on PCs where Windows was slow to answer "is FabKeep still running?"; it now always continues.)

**A size or "Fits" filter shows fewer files than expected**
Files that haven't been measured yet are measured in the background as soon as you use the filter — the status bar shows *Measuring sizes for the filter… N left*, and the view fills in.

**The sales tax for my area looks wrong**
In **Settings › Costs & selling**, check your ZIP code and, if your ZIP code covers more than one tax area, which one you picked. In states without free official rate files, the local rates are the ones you typed.

**Details says my model has mesh problems**
The model has holes, broken edges or flipped faces, which can slice wrong. In Bambu Studio or OrcaSlicer, right-click the model on the plate → **Fix model**; in PrusaSlicer, **Fix by Windows repair algorithm**. Many downloads with a few open edges still print fine.

**FabKeep asks whether to report a crash**
FabKeep crashed, or didn't close properly last time (e.g. it was ended in Task Manager or the PC lost power). **Report on GitHub** opens a filled-in bug form for you to check and submit; **Not now** forgets it. Turn the question off in **Settings › General**.

**A download wasn't moved into my library**
Check **Settings › Library › Downloads inbox**: it must be switched on, with a **Put them in** folder inside one of your library folders. Only files that arrive after you switched it on, and of the kinds that folder collects, are moved.

**An update doesn't arrive**
Make sure **Check for updates** is on in **Settings › General**, and click **Check now** — the message there says what's wrong if a check fails.

Still stuck? Report it — see [Feedback and Security](Feedback-and-Security). The built-in guide (**F1**) has more troubleshooting topics.
