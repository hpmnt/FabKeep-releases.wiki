# Supported files and programs

## File types

| Kind | Files | What FabKeep shows |
| --- | --- | --- |
| **3D print** | 3MF, STL, printer G-code (`.gcode`), Prusa binary G-code (`.bgcode`), Lychee resin projects (`.lys`) | 3D preview with plates and filament colours (3MF, STL); the slicer's stored preview (G-code); print time and filament |
| **CNC** | Vectric VCarve / Aspire (`.crv`, `.crv3d`), Carveco / ArtCAM (`.art`), Carbide Create (`.c2d`), toolpaths (`.nc`, `.tap`, `.ngc`) | Stored previews; Carbide Create drawn on its stock; toolpaths carved into a block of wood in 3D; material, tools and toolpaths |
| **Laser** | LightBurn (`.lbrn2`, `.lbrn`), Ruida jobs (`.rld`, listed) | The project's stored preview; layers with mode, power, speed and passes |
| **Cricut & vector** | SVG, DXF, Illustrator (`.ai`), EPS, AutoCAD (`.dwg`, listed) | The drawing, with its size (and whether it fits your Cricut or laser) |
| **CAD & 3D models** | Fusion 360 (`.f3d`, `.f3z`), FreeCAD (`.FCStd`), SketchUp (`.skp`), Blender (`.blend`), STEP / IGES, OBJ, FBX, glTF / GLB, PLY | Stored previews; STEP, IGES, OBJ, FBX, glTF and PLY in the 3D viewer |
| **Zip downloads** | `.zip` from MakerWorld, Printables, Thingiverse, Etsy … | A preview, every model inside in 3D (click one in the file list), the list of files inside, and **Extract here** (checked for viruses first, then unpacked into a new folder next to the zip, never overwriting anything) |
| **Images & PDF** | PNG, JPG, BMP, WebP, GIF, PDF | The picture or first page — collected only in folders where you tick *Images & PDF* |

Which kinds each folder collects is set in the folder's options.

## Programs FabKeep can open files in

FabKeep finds these automatically (also when installed on another drive). If one isn't found, choose its program file in **Settings › Programs › Browse…**.

**Slicers:** Bambu Studio, OrcaSlicer, PrusaSlicer, SuperSlicer, UltiMaker Cura, Creality Print, ElegooSlicer, Anycubic Slicer Next, QIDI Studio, QIDISlicer — plus any other slicer you add yourself.

**Maker programs:** LightBurn, Vectric Aspire and VCarve, Carveco Maker, Carbide Create, FreeCAD, Blender, SketchUp, Inkscape and Cricut Design Space.

Files of other types — or whose program isn't installed — open in whatever Windows uses for them.

**Drag and drop:** drag files, one or a whole selection, from FabKeep onto any of these programs, for example onto Bambu Studio to add them to the plate. It works the same as dragging from Explorer.

### Cricut Design Space

Design Space can't open a file handed to it by another program; everything goes in through its **Upload** button. When you choose **Open in Cricut Design Space**, FabKeep starts Design Space and shows the file in a small window — drag it from there onto Design Space's Upload page (or use **Show in folder** and Design Space's **Browse** button). Design Space accepts SVG, DXF, PNG, JPG, BMP and GIF.

## Mesh check

When you open an STL, 3MF, OBJ or PLY model, FabKeep checks its mesh: a closed, watertight surface is ready to slice. Holes (open edges), broken (non-manifold) edges and flipped faces are reported under **Details**, with tips on fixing them in your slicer.
- **Not flagged:** surfaces that only touch along an edge, and empty triangles, are mentioned but not counted as problems, because slicers handle them.
- **Checking everything:** **Filters › Only models with mesh problems** checks the rest of your library in the background.

## Zip safety

Before a zip is unpacked, FabKeep has it checked for viruses with whatever protection the PC has:
- **Microsoft Defender** (Windows' own antivirus): FabKeep asks it to scan the zip, including everything inside, before a single file is written. If it finds a threat, the zip is **not unpacked** and you see what was found.
- **Another antivirus** (Sophos, Norton, Bitdefender, McAfee …): Windows lets only that one scan, and it checks every file as it's unpacked. Any file it blocks is listed under the zip.
- **No antivirus running:** FabKeep says so and asks before unpacking.

Two more safeguards:
- **Programs left out:** programs and scripts (`.exe`, `.bat`, `.js`, `.ps1`, shortcuts …) aren't unpacked, because model downloads don't need them.
- **The internet mark stays:** unpacked files keep Windows' "downloaded from the internet" mark, as when you unpack in Explorer.

Both can be changed in **Settings › Library › Zip downloads**. The Downloads inbox follows the same rules: a zip with a threat, or one nothing could check, stays zipped.

## Size check (wrong units)

STL and OBJ files have no units, so slicers read the numbers as millimetres. A bracket drawn 2 inches long comes in 2 mm long, 25.4 times too small.
- **Flagged:** FabKeep flags models that are only a few millimetres big (when the others in their folder are too) or bigger than any printer, under **Details › Size check**.
- **Fixing it:** **Fix…** lets you pick ×25.4 (inches), ×10 (cm), ×1000 (metres) or your own scale. It shows the new size, then saves a scaled copy next to the original, e.g. `Bracket (×25.4).stl`. The original stays as it is.
- **3MF and other files:** scale them in your slicer. FabKeep tells you the percentage.
- **Finding them all:** **Filters › Only models whose size looks wrong**.

## Versions and remixes

Under **Versions & remixes** in the details panel:
- **Linking:** link a file as **a newer version of** or **a remix of** another file. FabKeep also offers to link files in a folder whose names differ only by a version mark (*Dragon v1*, *Dragon v2*).
- **Credit:** a remix with no designer or license of its own takes the original's, so listings ("Remix of … by …"), price lists and shared zips credit the right person.

## Share as a zip

Select files, right-click them and choose **Share as a zip…**:
- **CREDITS.txt:** the zip includes each model's designer, license and link, plus a note of your own.
- **Licenses:** bought models and licenses that don't allow passing the files on (e.g. MakerWorld's Standard Digital File License) are flagged, with **Leave them out**.

## Machines

Under **Printers & machines** you can add:

- **3D printers** — models and build volumes read from your slicers (Bambu Studio, OrcaSlicer, QIDI Studio, PrusaSlicer, QIDISlicer), with Bambu Lab and QIDI models built in; filaments, including your own Bambu Studio and QIDI Studio presets
- **CNC routers** — e.g. Shapeoko and Carbide Nomad presets
- **Lasers** — CO2 laser bed sizes
- **Cutting machines** — Cricut Maker 3, Maker, Explore 3, Explore Air 2, Venture, Joy Xtra and Joy, with the cut area of their mats

Presets are typical values — check them against your machine. Lasers, CNC routers and cutters also keep a [settings library](Workshop#settings-library-laser-cnc-cricut) of what worked for each material.
