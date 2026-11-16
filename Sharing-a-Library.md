# Sharing a library between PCs

Several PCs in a shop or office can use **one** FabKeep library: the same files, categories, machines, projects, materials and orders everywhere, and a change made on one PC shows up on the others within a moment. Everyone signs in with their own name, and the owner decides what each person may do.

> New in 0.1.88 (open beta); sharing in the background since 0.1.89. The installer asks how you'll use FabKeep on the PC (just this PC / share its library / use another PC's library) and FabKeep's first start takes it from there.

## On the PC that has the library (the host)

1. **Settings → Sharing**: create your **owner account** (user name and password).
2. Tick **Share this library with other PCs on my network**. If Windows asks whether FabKeep may use the network, allow it on **private** networks.
3. Share the library folders themselves in Windows (right-click the folder → **Properties → Sharing**), so the other PCs can open the files. FabKeep tells you when one isn't shared yet.
4. **Add a person…** for everyone who will use it, and tell them their user name and password.

The tab shows a **security code**. The other PCs see the same code when they connect — if it is different, don't connect.

## Keep sharing when FabKeep is closed

Settings → Sharing → **Keep sharing when FabKeep is closed**: type the owner's user name and password and click **Share in the background…** (Windows asks for administrator permission once). The **FabKeep Server** service then keeps the library shared all the time — after a restart, and while the host sits at the Windows sign-in screen.

- FabKeep must be installed **for anyone who uses this computer** (a service has to run from Program Files).
- The library moves to `C:ProgramDataFabKeepServer` (readable only by the service and administrators). The service runs as its own limited Windows account and may change only that folder and your library folders; the firewall lets FabKeep in on private networks only.
- FabKeep on the host then shows "Connected to this PC's FabKeep Server". PCs already connected keep working.
- Deleted files go to a `.FabKeep trash` folder inside their library folder for 60 days — **Settings → Sharing → Recently deleted files…** puts them back or deletes them for good.
- The owner can save backups from any PC; automatic backups run on the host.
- Importing a backup, the Downloads inbox and 3D design aren't available while it's on yet. **Stop sharing in the background** brings the library back into the app.

## On the other PCs

1. **Settings → Sharing → Connect to another PC's library…**
2. Type the host PC's name (or IP address) and click **Find**.
3. Check the security code, sign in — FabKeep starts again with the shared library.

The PC's own library stays as it was; **Disconnect — use this PC's own library** switches back any time.

## People and permissions

| Role | May |
|---|---|
| **Viewer** | Browse, search, 3D preview, open files in their programs, print checklists |
| **Editor** | + categories, tags, notes, Made it, maintenance, projects, materials, AI sorting |
| **Manager** | + machines, deleting files, orders (with the money permission) |
| **Owner** | Everything, including people, library folders and the library's settings |

Each person only sees what they may use (a viewer gets no edit or delete buttons; Settings shows only their tabs).

**May see costs, prices, orders and sales** is a separate tick: without it, print costs, prices, orders, the year report and selling settings aren't shown at all.

## When the host is away

Each PC keeps the last copy of the shared library it saw, with its previews. If the host can't be reached, **Look at the last copy (read only)** lets you browse and search it; FabKeep switches back to the live library by itself when the host answers.

## Good to know

- Each PC keeps its own window, theme, views, program locations and update settings.
- Library folders, the Downloads inbox, backups and 3D design are set up on the host for now.
- Previews are drawn by whichever PC shows a file first and kept on the host for everyone.
- Everything between the PCs is encrypted; passwords are only stored in scrambled form; 10 wrong passwords in a row pause sign-ins from that PC for 5 minutes.
- Local network only — FabKeep doesn't make your library reachable from the internet.
