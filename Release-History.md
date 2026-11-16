Everything that changed in each version since the beginning, newest first. FabKeep was called **PrintVault**, **Meshkeep**, **PrintAtlas**, **ModelVault** and **Modelith** before it became **FabKeep** in 0.1.45. Dates are when each version was built (2026).

Releases from 0.1.53 on are published at [FabKeep-releases](https://github.com/hpmnt/FabKeep-releases/releases). Earlier versions were private test builds.

---

## November 15 — one library for the whole shop

### 0.1.90
- **A shared library shows each person what they may use**: viewers don't get edit and delete buttons, people without the money permission don't see Orders, prices or print costs, and Settings shows only the tabs they may change. The status bar shows who is signed in.
- **Recently deleted files** (Settings → Sharing): while the library is shared in the background, deleted files can be put back — with their categories, tags, notes and history — or deleted for good, by managers and the owner from any PC.
- **Backups of a shared library**: the owner can save a backup from any PC (the host makes it and sends it over), and automatic backups work while the library is shared in the background.
- **The last copy when the host is away**: each PC keeps the last copy of the shared library and its previews. If the host can't be reached, **Look at the last copy (read only)** lets you browse and search it; FabKeep goes back to the live library by itself when the host answers.
- In a shared library, deleting says where the files go (the host's trash) and how to get them back.

### 0.1.89
- **Keep sharing when FabKeep is closed** (Settings → Sharing): the new **FabKeep Server** service keeps the library shared in the background — after a restart and while the host PC sits at the Windows sign-in screen.
  - Turn it on with the owner's password; Windows asks for administrator permission once. FabKeep needs to be installed for anyone who uses the PC (it tells you if it isn't).
  - Built to be safe: the service runs as its own limited Windows account (not as SYSTEM), only from Program Files, may change only its own data and your library folders, keeps its data where only it and administrators can read it, and the firewall lets FabKeep in on private networks only.
  - FabKeep on the host then uses the library through the service like every other PC; PCs already connected keep working. If the service ever stops unexpectedly it starts again by itself.
  - Files deleted while it's on go to a ".FabKeep trash" folder in their library folder for 60 days (a service has no Recycle Bin).
  - **Stop sharing in the background** brings the library back into the app.
- **The installer asks how you'll use FabKeep on the PC**: just this PC, sharing its library, or using a library shared from another PC — FabKeep's first start then walks through the sharing set-up or connecting.
- Updates stop the service before replacing FabKeep's files and start it again afterwards; uninstalling FabKeep removes the service (its library stays).

### 0.1.88
- **Share your library with the other PCs on your network** (Settings → **Sharing**): the same files, categories, machines, projects, materials and orders on every PC, and changes show up everywhere within a moment.
  - **Everyone signs in with their own name.** The owner adds people and chooses what each may do: **Viewer**, **Editor**, **Manager** or **Owner**, plus a separate tick for seeing costs, prices, orders and sales.
  - **Connecting:** Settings → Sharing → **Connect to another PC's library…**, type the host's name, check the security code, sign in. The PC's own library stays as it was; **Disconnect** switches back.
  - **Safe on the network:** everything is encrypted, the host's certificate is checked every time (a PC pretending to be the host is refused), passwords are only stored scrambled, and repeated wrong passwords are paused.
  - Each PC keeps its own window, theme, views and program locations. Previews are drawn by whichever PC shows a file first and kept on the host for everyone.
  - For now the library is shared while FabKeep is open on the host PC. Coming next: sharing in the background, even at the Windows sign-in screen, and choosing this in the installer.

## November 15 — getting ready for shared libraries

### 0.1.87
- **Under the hood: FabKeep's library engine now runs on its own.** Everything that reads or changes your library (files, categories, orders, materials, AI sorting, backups, the Downloads inbox) was moved into a separate part of the app, apart from the window. Nothing looks or works differently — this is the groundwork for sharing one library between several PCs on your network, coming in the next updates.

## November 15 — deleting files

### 0.1.86
- **Fixed: an updated model didn't seem to arrive.** Deleting a file in FabKeep and then adding a new file with the exact same name (an updated version of a model) gave the new file the old one's data — its old "added" date, so it sorted to the bottom of "newest first", and the old file's preview picture. Now a different file under the same name is a new file: at the top, with its own preview. Only the very same file restored from the Recycle Bin gets its old categories, tags and history back.
- **Clean up missing files:** Settings → Library → **Clean up missing files…** takes files you deleted or moved in Explorer off your library in one go. Nothing on the disk is touched, files on a drive that isn't plugged in are left alone, and a file that turns up again within 60 days gets its data back.

### 0.1.85
- **Delete files from your library:** select them and press **Delete**, or right-click → **Delete…**, or click the bin in the details panel or next to a copy on the Duplicates page.
  - Before anything goes, FabKeep shows which files go and what it knows about them: a Made-it history, orders, projects.
  - The files go to the **Windows Recycle Bin**, never deleted for good.
  - **Restore a file from the Recycle Bin within 60 days** and FabKeep lists it again with its categories, tags, notes, history, print cost and photos.
  - Orders keep their items as they were, and projects show a deleted part as missing.
  - Only files inside your library folders can be deleted. A file on a drive without a Recycle Bin is left alone, with a message.

## November 11 — maintenance on paper

### 0.1.84
- **The maintenance checklist prints directly:** **Print…** opens Windows' print dialog, where you pick your printer, copies and so on. **Save PDF…** is still there if you want a copy to keep or open on your phone.

### 0.1.83
- **Print a maintenance checklist** to take out to the shop: click **Print checklist…** in the Maintenance due box on Printers & machines, or in a machine's Log maintenance window.
  - Pick the machines (the ones with something due are picked to start with) and whether to print the tasks that are due and overdue, or all recurring tasks.
  - The PDF lists each machine with its tasks: a tick box, how overdue each one is, how often it's due and when it was last done.
  - It has room to write the date and notes, a section for anything else you did, and your workshop's name and logo.
  - Back at the computer, click Done today for what you ticked off, so the reminders start over.

## October 25 — tools for selling

### 0.1.82
- **Import from Etsy** (Orders page): bring in your Etsy orders, this year's and older ones, from the spreadsheets Etsy lets every seller download (Shop Manager › Settings › Options › Download Data › Orders and Order Items). No Etsy login or connection is needed.
  - Each order keeps its Etsy order number, date, buyer, items, prices, coupons, variations and shipping. Shipped and unshipped orders get the right status.
  - **Your listings are matched to your library files** by name or SKU, and you check the matches before importing. Linked listings get the file's print cost, so the profit and best sellers are right.
  - Import again whenever you like: orders already in FabKeep are skipped, and your matches are remembered.
  - Imported orders appear in Orders, the overview, best sellers and the year report.

### 0.1.81
- **Your workshop: name, contact lines and logo.** Set them once in Settings › Costs & selling › Your workshop; the setup asks for the name too.
  - The name replaces "Workshop" in the sidebar.
  - **Invoices and receipts** get your name, contact lines and logo at the top.
  - **Price lists** show the logo next to the title, with your name and contact line under it.
  - The **year report** and **production plans** are titled with your name ("Prairie Print Shop — Year report 2026") and carry the logo.
  - **Listings** say "Made to order at …", and **shared zips** say who shared them.
  - You can still change the name or address on a single invoice or price list, or leave the logo off.
  - The name, contact lines and logo are included in backups.

### 0.1.80
- **See every model inside a zip:** click any STL, 3MF, OBJ or PLY in a zip's file list to see it in the 3D preview without unpacking, e.g. a spider's body and then each leg. The one shown is highlighted.
- **Zips are checked for viruses before unpacking:**
  - With **Microsoft Defender**, FabKeep has it scan the zip and everything inside first. If it finds a threat, the zip isn't unpacked and you see what was found.
  - With **another antivirus** (Sophos, Norton, Bitdefender …), that antivirus checks each file as it's unpacked, and any file it blocks is listed.
  - With **no antivirus running**, FabKeep warns you and asks first.
  - The Downloads inbox follows the same rules: a zip with a threat, or one nothing could check, stays zipped.
- **Safer unpacking:**
  - Programs and scripts (.exe, .bat, .js, .ps1, shortcuts …) are left out, since model downloads don't need them.
  - Unpacked files keep Windows' "downloaded from the internet" mark, as when you unpack in Explorer.
  - Both are in Settings › Library › Zip downloads.

### 0.1.79
- **Batch planner:** "I need 20 of these and 6 of those".
  - It works out the plates, the print time and the filament.
  - Plates are shared over your printers, and you get a ready-by date at your printing hours per day.
  - Open it with **Plan** on the Orders page (everything on open orders), **Plan the rest…** in a project, or right-click → **Plan a batch…**.
  - **Put on To make**, or save the plan as a PDF.
- **Projects (Workshop › Projects):** keep the parts of one build together, even across folders: a Voron, a cosplay helmet, a kit you sell.
  - Set how many of each part you need and the colour, then tick them off with − / + as they're printed.
  - Right-click files → **Add to a project…**.
- **Size check for wrong units:** an STL drawn in inches comes into the slicer 25.4× too small.
  - FabKeep flags models that look drawn in inches or metres.
  - **Fix…** saves a scaled copy next to the original, after showing the new size and which printers it fits.
  - A new filter finds them all.
- **Versions and remixes:** link a remix to its original, or keep v1, v2 and v3 of a design together, in the details panel.
  - FabKeep offers to link files in a folder whose names differ only by a version mark.
  - A remix takes over the original's designer and license, so listings and shared zips credit the right person.
- **Share as a zip:** right-click files → **Share as a zip…** for one zip with a CREDITS.txt listing each designer, license and link, plus a note of your own.
  - Bought and personal-use models are flagged, with **Leave them out**.
- **Settings library for lasers, CNC routers and cutters:** keep the settings that worked for each material.
  - Laser: power, speed, passes and line interval. CNC: bit, feeds, depth and RPM. Cutter: blade and pressure.
  - They show in the details panel for a job in that material, and in **I made this…** as you type the material.
- **Spoolman:** if you run Spoolman, set its address in Settings › Costs & selling.
  - Its spools appear under Materials.
  - Filament you log with **I made this** is taken off in Spoolman too.
- Backups now include projects, machine settings, version links and your own photos.

### 0.1.78
- **License warning when you sell:** a model marked personal use only is flagged when it goes into an order, a price list or a listing.
  - Orders and listings show a warning; price lists add **Leave them out**, which takes them all off.
  - It doesn't stop you: if you bought a commercial license, set **Commercial use allowed** under Designer & license and the warning goes away.
- **Invoices and receipts:** open an order (or right-click it) and choose **Invoice / receipt…** for a PDF to give the customer.
  - An invoice says when payment is due; a receipt is marked paid, with how it was paid.
  - It shows your shop name and address, the items with small pictures, shipping, and sales tax as you charge it.
  - For Etsy and other shops that collect sales tax, it says so.
- **Your own photo as a model's picture:** click the ★ on a photo in the Made log, or **Add your photo…**.
  - Your photo then shows on the tile, in lists, on price lists and on invoices instead of the render.
  - **Use the preview** switches back. Photos are included in backups.
- **Write a listing:** right-click a model and choose **Write a listing…**.
  - You get a title (up to 140 characters), a description with the size in mm and inches, and 13 Etsy-sized tags.
  - The price to ask on each of your shops is shown too.
  - When the license allows selling with credit, the description adds "Design by …".
  - Copy each part, or **Copy all**. With AI set up, **Polish with AI** rewrites it from the same facts.
- **Year report** (Orders page): the year month by month, by shop and best sellers.
  - It covers sales, shipping, fees, costs, the sales tax you owe and profit, plus the income tax to set aside if you set a rate.
  - Save it as a PDF, or as a spreadsheet for your accountant.

## October 17 — the workshop

### 0.1.77
- **Drag files into your slicer:** drag files, one or a whole selection, from FabKeep's grid or list onto Bambu Studio, OrcaSlicer, PrusaSlicer or Cura to add them to the project that's open there.
  - It works with any program that takes dropped files, such as LightBurn or Explorer.
  - Dropping on a category, Favorites or To make inside FabKeep works as before.

### 0.1.76
- **Your time in the print cost:** set your rate per hour and your hands-on minutes per print (slicing, starting it, cleanup, packing) in Settings › Costs & selling and in the setup.
  - The print cost adds a **Your time** line.
  - Only the minutes you spend count, not the hours the printer runs by itself.
  - You can change the minutes for each file; they're saved with it.
- Selling prices, price lists and new orders include your time through the print cost.

### 0.1.75
- **Sales tax in the print cost:**
  - Where you collect sales tax yourself (craft fairs, cash, your own site), the print cost now shows it and your **profit after sales tax**.
  - **What to charge** shows the same, and so do **Orders**.
- **New choice** (Settings › Costs & selling): sales tax where you collect it yourself
  - **comes out of my price**: the default; you charge the price shown, and the tax is paid from it;
  - **is in my price tags**: the tag is raised so you keep your profit;
  - **is added on top**: the buyer pays it.
- **Card fees:** these are no longer counted on sales tax that the buyer doesn't pay.

### 0.1.74
- **Copyright notice:** "© 2026 FabKeep. All rights reserved." on the start-up screen, in the status bar, in Settings › About and at the end of the help guide (the same notice as in the license agreement).
- **Fix:** the Materials page said "1 sheets" for a single-sheet pack.
- **Help guide:** the Workshop overview, Orders and Materials sections have pictures; screenshots refreshed.

### 0.1.73
- **Settings in tabs:** General, Programs, Library, Costs & selling, AI features, Backup and About, instead of one long page. F1 opens the help for the tab you're on.
- **What's new:** after an update, FabKeep shows the release notes of every version since the one you had. Click the version number at the bottom right to read them any time.
- **Orders** (Workshop › Orders):
  - Log what you sold and where, from right-clicked files or as custom items.
  - FabKeep works out each channel's fees, your cost to make, your profit, and the sales tax you owe.
  - Totals per month, quarter or year, with a status for each order, and an Export to a spreadsheet (CSV).
- **Materials** (Workshop › Materials):
  - Filament spools, resin, sheets and vinyl, with what you paid.
  - "I made this" takes what you used off what's on hand, and warns when you're running low.
  - The print cost calculator uses your real price per kg.
- **What worked:**
  - "I made this" reads the settings a print was sliced with (printer, profiles, filament, layer height, temperatures, plate, infill, walls, supports) from sliced Bambu/Orca/QIDI projects and PrusaSlicer, Orca, Bambu or Cura G-code, and keeps them with the entry.
  - Mark each attempt as turned out well or failed. The last good settings show as **What worked**.
- **Price list:** right-click models → **Make a price list…** for a printable PDF with pictures, sizes and prices for a shop or a craft fair, rounded to .99 if you like.
- **Workshop overview** (Workshop › Overview):
  - What you made, machine time, filament used, sales and profit for any period.
  - What needs doing: open orders, To make, maintenance due, materials running low.
  - Activity by machine, recently made, and best sellers.
- **Mesh check:**
  - STL, 3MF, OBJ and PLY models are checked for holes, broken (non-manifold) edges and flipped faces when you open them.
  - The result shows in Details. **Filters → Only models with mesh problems** checks the rest of your library.
- **Downloads inbox** (Settings › Library): new model files and zips in your Downloads folder are moved into a library folder as soon as they finish downloading, with zips unpacked.
- **Saved views:** keep a combination of view, filters, file type and search in the sidebar. Right-click a view to rename, update or remove it.
- **Crash reports, opt-in:** after a crash, FabKeep offers to report it on GitHub, with the details filled in and personal details removed. Nothing is sent unless you submit the form.
- Backups now include orders and materials.

## October 16 — taxes, setup and update fixes

### 0.1.72
- **Designer & license found for you:**
  - **What FabKeep reads:** the notes that come with downloads, both next to a file and inside zips. That covers Thingiverse's `LICENSE.txt`, `README.txt` and attribution cards, Creative Commons statements, shop "personal use" licenses, and `.url` shortcuts.
  - **When:** in the background as files arrive.
  - **On demand:** **Find** for one file, **Find designer & license** for a selection, or **Find designers & licenses** for the whole library (Filters, or Settings › Library).
  - **What's never changed:** your own entries.
- **License names:**
  - Thingiverse's codes (e.g. *cc-nc-sa*) become full names (*CC BY-NC-SA*).
  - A folder or zip holding several licenses shows *Several: …* and counts the strictest one.
  - MakerWorld Exclusive License counts as personal use.

### 0.1.71
- **Fix:** the update check could pick up a GitHub tag that had no release behind it and then fail every time with *"The newest release on GitHub has no latest.yml"*. FabKeep now always takes the release GitHub marks as **Latest**.

### 0.1.70
- **New setup step, Costs & selling:** electricity price, failure rate and profit; each printer's power, price and lifetime; and, if you sell, your location (sales tax) and your shops.
- Each printer's **Edit** dialog has a new **Running costs** section.
- The setup summary lists your costs and shops.

### 0.1.69
- Same as 0.1.68 with a new version number, used to confirm that updating now works end to end.

### 0.1.68
- **Fix:** an update could close FabKeep and never bring it back. On some PCs the installer's "is FabKeep still running?" check (through Windows' WMI) never answered. The installer now uses a simpler check that always answers and stops waiting after a few seconds.

### 0.1.67
- **New: selling prices with fees and sales tax.** Each print's cost shows the price to charge on each place you sell (Etsy, eBay, Amazon Handmade, your own website, craft fairs, cash), so that after that channel's fees you keep your cost plus your profit.
- **US sales tax from your ZIP code:**
  - In the 24 Streamlined Sales Tax states, which publish free official rate files, the state, county, city and special-district rates are filled in and kept up to date automatically.
  - In other states the state rate is filled in and you add local rates by hand.
- **Other countries:** VAT/GST is filled in automatically (in Canada, by province).
- **Taxes per channel:** marketplaces that collect tax (Etsy, eBay, Amazon) don't count it as your cost. Craft fairs and your own site add it on top, or take it out if your price tags include tax.
- **Optional:** Etsy Offsite Ads pricing, and a share of profit set aside for income tax.
- Fees and rates update on their own, and every price follows. Shipping isn't included.
- **Changed:** the cost calculator's "Markup" is now "Profit (% of cost)".

### 0.1.66 (includes the 0.1.65 test build)
- **Zip downloads:**
  - Zips appear in the library with a preview, a list of their contents and the model inside in 3D.
  - **Extract here** unpacks a zip into a new folder next to it. Nothing is overwritten, and unsafe zips are refused.
- **Workshop log:**
  - A **To make** list.
  - **I made this…** records what you made, with date, machine, material, a note and a photo. A **Made** view shows everything you've made.
- **Print cost calculator:** filament, electricity, machine wear and failed prints give the cost per good print. Print time and filament weight are read from G-code and sliced Bambu Studio/OrcaSlicer projects.
- **Designer, source and license:**
  - Each design keeps its designer, link and license, and shows whether commercial use is allowed.
  - MakerWorld files fill this in themselves.
  - Can be set for many files at once.
- **Duplicates:** finds copies by content, not by name. FabKeep never deletes anything.
- **Filters:** fits a chosen printer or machine, longest side, date added, made / to make, license, and files without a category.
- **Automatic backups:** daily, weekly or monthly into a folder you choose. "Made it" photos are included in backups.
- **AI sorting:**
  - **Accept the sure ones** accepts every suggestion above a confidence level, in one click.
  - New files are sorted automatically.
  - The names of files inside a zip help the AI sort it.
- **Fix:** G-code files without a stored picture lost their print time and filament details.

## October 15

### 0.1.64
- **QIDI 3D printers:**
  - **Slicers:** QIDI Studio and QIDISlicer are detected, can be the default slicer, and appear under *Open in…*.
  - **Printers:** the QIDI models are listed with their build volumes, even without a QIDI slicer installed.
  - **Filaments:** your QIDI Studio filament presets come first in a QIDI printer's filament list, with their colours.
  - **Build plate:** the printer selected in the slicer is used for the 3D preview.
  - **3MF projects:** QIDI Studio projects show plates and colours.

## October 14

### 0.1.63
- **Log maintenance** button on every printer and machine card: **Done today** for recurring tasks, or log anything else on any date, with a note, without opening Edit.
- **Fix:** card buttons no longer run past the edge of the card.

### 0.1.62
- **Beta feedback › Report a bug…** now opens FabKeep's GitHub issue tracker.
- Private bug reports can still be sent by email.

## October 12 — beta, licensing and online updates

### 0.1.61
- **Update checks:** FabKeep also checks for new releases every hour while it's open (the interval can be changed), and after the PC wakes from sleep.
- Settings › Updates shows when it last checked.

### 0.1.60
- **Cricut cutting machines:**
  - **Machine presets:** Maker, Explore, Venture and Joy models, each with its cut area.
  - **Upkeep tasks** for Cricut machines.
  - **Upload help:** an *Open in Cricut Design Space* window shows the upload steps, with a file you can drag straight onto Design Space's Upload page.
- **SVG sizes:** an SVG shows its real size (Illustrator files included) and whether it fits your cutter.
- **Cricut & Crafts** starter categories.

### 0.1.59
- **3D preview:**
  - Models load in the background, so FabKeep no longer freezes while a big model opens.
  - 3MF files open 3–12× faster (88 MB: 59 s → 5 s) and use far less memory.
- **Large view:** double-click the preview to open it full-screen.
- **Slower PCs:**
  - Lower resolution while turning a model.
  - A lighter mode on PCs without graphics acceleration.
  - New **3D preview quality** setting.
- **Fix:** some painted 3MFs lost their colours.

### 0.1.58
- **Help guide:** all screenshots retaken and three new pictures added. A check confirmed that every "?" link and picture works.
- Built as the bridge release to the new update address.

### 0.1.57
- **Update address:** updates now come from the official `hpmnt/FabKeep-releases` repository. This was the bridge release from the old address.

### 0.1.56
- Same as 0.1.55 with a new version number, used to test the new update window.

### 0.1.55
- **Update window:** shows download progress, then a 10-second countdown. FabKeep closes, installs silently and reopens.
- **Restart now** or **Later**.
- The countdown waits if AI sorting or a 3D design is running.

### 0.1.54
- During the beta, releases marked "pre-release" were also offered as updates. (0.1.71 later went back to the *Latest* release only.)

### 0.1.53
- **First public update channel:** a releases-only GitHub repository, used by default.
- **Clearer update errors:** private repository, no release, or missing `latest.yml`.
- **Installer name** without spaces (`FabKeep-Setup-x.exe`), so GitHub download links work.
- **`npm run release`** builds and publishes in one step.

### 0.1.52
- **"Claude — my subscription"** is back for AI sorting and 3D design, as before.

### 0.1.51
- **Free, closed freeware** with a short EULA (Oklahoma law), shown in the installer.
- **About & licenses** in Settings: version, EULA and full third-party notices.
- **OpenCascade:** the STEP/IGES viewer library (LGPL) ships as separate, replaceable files.

### 0.1.50
- **Bambu Studio filaments:** your own presets appear first when setting up a Bambu Lab printer, with colours.
- **Add all filaments:** one button adds them all.

### 0.1.49
- **Send your report window:** open a new message in Gmail, Outlook.com or your email app, or copy the text, then drag the report file into the email. This fixes reports when Chrome is the default email handler.

### 0.1.48
- **Fix:** "nullnullnull" in feedback reports. Fixed at the source, so empty parts can't show as "null" anywhere in the app.

### 0.1.47
- **Feedback address:** reports and survey answers go to fabkeepai@gmail.com.

### 0.1.46
- **Open beta:**
  - A Beta label on the sidebar, window title, splash, status bar and guide.
  - **Beta feedback** menu: report a bug, suggest an idea, something is confusing.
  - End-of-beta survey with 10 questions.

### 0.1.45 — renamed to FabKeep
- **New name: FabKeep.** The library moves across automatically.
- **Full library backups:**
  - Export can include library data (categories, tags, notes, AI learning, design history) and preview pictures, as a `.zip`.
  - Import merges and never deletes. Folders that moved are matched to their new location.
  - API keys and access codes are never exported.

### 0.1.44
- **First-run setup walkthrough:** folders, categories, machines, programs and settings.
- **Optional features:** AI sorting and AI 3D design are off by default and turned on in Settings.
- **Program detection** also asks Windows' list of installed programs and finds programs on other drives.
- **Check again** in Settings › Programs.
- **Slicer fallback:** if the default slicer isn't installed, STL and 3MF files open in another one.

## October 11 — maker formats and CNC

### 0.1.43
- **Machines page:** *Add 3D printer / CNC router / laser* moved to the top right, apart from your machines.

### 0.1.42
- **AI sorting:** files that only share one word (e.g. *plush_bunny* and *plush_lion*) are no longer grouped as one model, so each one is sorted on its own.

### 0.1.41
- **Category picker in the details panel:** *Filed in*, search, recently used, and an A–Z list with folding and a letter strip.
- **Settings export and import**, without secrets.

### 0.1.40
- **AI 3D design with local models:** a tested Fusion API guide for the model and correct centimetre units, and a run is no longer treated as finished when the model only describes a plan.

### 0.1.39
- **3D design with your local AI** (LM Studio, Ollama) as a new provider, with its own model choice. No desktop app needed.

### 0.1.38
- **CNC toolpath preview:** `.nc/.tap/.ngc` files are shown as a carved block of material, with tool shapes read from the file.
- **New look and visual identity.**
- **Help guide** redone.

### 0.1.37
- **Drag and drop:** drag files, one or a selection, onto categories in the sidebar.
- **Shift-drag** moves files out of the current category instead of adding.
- **Favorites:** drop files on Favorites to star them.
- **Undo** after a drop.

### 0.1.36
- **Category descriptions:**
  - Rules the AI follows when sorting.
  - **Draft with AI** writes first versions from the files you've already filed.

### 0.1.35
- **AI sorting:** back to its best accuracy (85% first pick, 92% among suggestions).
- **Fix:** answers that ran out of length left files unsorted.

### 0.1.34 (includes the 0.1.33 test build)
- **Laser, CNC and print job details** in the details panel:
  - **LightBurn:** layers with power, speed and passes.
  - **Vectric and Carveco:** material and tools.
  - **Carbide Create:** toolpaths with tool, depth, feed and spindle speed.
  - **G-code:** run time and filament.
- **Fit checks** for CNC and laser machines.
- **Open each file** in the right program.

### 0.1.32
- **Maker formats** in the library, each with a preview:
  - **Laser:** LightBurn.
  - **CNC:** Vectric VCarve/Aspire, Carveco, Carbide Create, G-code toolpaths.
  - **CAD:** Fusion 360, FreeCAD, SketchUp, Blender, plus OBJ/FBX/glTF/PLY in 3D.
  - **Vector:** SVG, DXF, AI, EPS.
  - **Images and PDF.**
- **File types per folder:** choose which kinds of file each folder includes.
- **CNC routers and lasers** as machine types.

## October 10 — the first big week

### 0.1.31
- **Security hardening:**
  - **Library protection:** a damaged library file falls back to the backup and can't be wiped.
  - **Hostile files:** "zip bomb" and damaged 3MFs are harmless.
  - **Crash recovery:** a file that crashes the preview is skipped next time.
  - **Updates:** stricter checks.
  - **App bridge:** tighter limits between the window and the background process.

### 0.1.30
- **Splash screen** stays up for at least 5 seconds while the library loads.

### 0.1.29
- **New logo:** a layered monolith.
- **Start-up splash screen.**

### 0.1.28 — renamed to Modelith
- **New name: Modelith**, tagline *"Your entire 3D library. One place."*

### 0.1.27 — renamed to ModelVault
- **New name: ModelVault.** The library moves across automatically.

### 0.1.26
- **Category filters:** filter boxes for the category chips in the details panel and the sidebar. Enter files the selection into the first match.

### 0.1.25
- **API key for the local AI server**, stored encrypted and sent with every request.

### 0.1.24
- **Subcategories:**
  - Nest categories by dragging or right-clicking; parents can fold.
  - A parent shows its own files plus everything below it.

### 0.1.23 (includes the 0.1.22 test build)
- **AI accuracy:**
  - File-name noise is removed before sorting.
  - The AI decides by what the object is.
  - Similar files can't overrule a confident answer. This fixed the penguin filed under Fish.

### 0.1.21
- **`_Recently Added` as an inbox:** new downloads land there and leave once they're filed.
- **Sort all** includes the inbox.
- **Inbox** checkbox for any category.

### 0.1.20
- **Gemma 3 27B** for AI sorting (85% first pick).
- **Model loading:** FabKeep loads the chosen model into LM Studio with settings that fit the graphics card.

### 0.1.19
- **Parts kept together:** parts of one model are detected and sorted together, as one row with **Apply to all**.

### 0.1.18
- **Fix:** AI runs stalled. Similar-file lookups are now batched, so LM Studio no longer swaps models for every file.
- **Progress** is shown from the start.

### 0.1.17
- **AI learning:** the AI learns from how you sort, using similar files you've filed and your corrections.
- **Keep / Undo** for files the AI filed on its own.

### 0.1.16 — renamed to PrintAtlas
- **New name: PrintAtlas**, with the map-pin-and-cube logo. The library moves across automatically.
- **Fix:** the last changes were lost when quitting through "Restart & install".

### 0.1.15
- **Sort all uncategorized files with AI:**
  - Runs in the background.
  - Skips files the AI already handled.
  - Makes preview pictures first.
  - Resumes after interruptions.

### 0.1.14
- **AI category suggestions (phase 1):** local AI (LM Studio) or cloud AI suggests categories from the file name, the 3MF description and the preview picture. Ideal new categories are suggested too.

### 0.1.13
- **Built-in help guide:**
  - About 20 sections with screenshots, in the app's own style.
  - A **?** next to every part of the app, and **F1** for the topic you're on.

### 0.1.12
- **3MF colours:** the 3D viewer shows Bambu Studio and OrcaSlicer files in their real filament colours, including painted colour.

### 0.1.11
- **Multi-plate 3MF projects:**
  - A plate count badge on tiles and in the list.
  - A plate menu in the viewer: all plates side by side, or one plate alone.
  - A fit check for each plate.

## Before October 10 — PrintVault and Meshkeep (0.1.0 – 0.1.10)

The first versions were built as **PrintVault** and renamed **Meshkeep**. Their individual change notes weren't kept. By 0.1.10 the app had:
- A library of `.3mf` and `.stl` files from watched folders, scanned in the background and built for 60,000+ files.
- Categories, tags, notes and favorites.
- Preview pictures from 3MF files or drawn from the model.
- A 3D preview with build plates.
- Sending files to Bambu Studio or another of the 8 detected slicers.
- Printers with Bambu, Orca and Prusa profiles and a maintenance log.
- AI 3D design in Fusion 360 through Claude or ChatGPT.
- Encrypted storage for access codes and keys.
