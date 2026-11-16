# Sharing a library between PCs

Several PCs in a shop or office can use **one** FabKeep library: the same files, categories, machines, projects, materials and orders everywhere, and a change made on one PC shows up on the others within a moment. Everyone signs in with their own name, and the owner decides what each person may do.

> New in 0.1.88 (open beta). For now the library is shared while FabKeep is open on the host PC; sharing in the background — even while the host sits at the Windows sign-in screen — comes in a following update.

## On the PC that has the library (the host)

1. **Settings → Sharing**: create your **owner account** (user name and password).
2. Tick **Share this library with other PCs on my network**. If Windows asks whether FabKeep may use the network, allow it on **private** networks.
3. Share the library folders themselves in Windows (right-click the folder → **Properties → Sharing**), so the other PCs can open the files. FabKeep tells you when one isn't shared yet.
4. **Add a person…** for everyone who will use it, and tell them their user name and password.

The tab shows a **security code**. The other PCs see the same code when they connect — if it is different, don't connect.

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

**May see costs, prices, orders and sales** is a separate tick: without it, print costs, prices, orders, the year report and selling settings aren't shown at all.

## Good to know

- Each PC keeps its own window, theme, views, program locations and update settings.
- Library folders, the Downloads inbox, backups and 3D design are set up on the host for now.
- Previews are drawn by whichever PC shows a file first and kept on the host for everyone.
- Everything between the PCs is encrypted; passwords are only stored in scrambled form; 10 wrong passwords in a row pause sign-ins from that PC for 5 minutes.
- Local network only — FabKeep doesn't make your library reachable from the internet.
