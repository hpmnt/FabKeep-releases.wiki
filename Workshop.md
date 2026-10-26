# Workshop: orders, materials, projects, selling and the overview

The **Workshop** section in FabKeep's sidebar is for the business side of making: what you sold, what's on the shelf, and how the workshop is doing. Everything here stays on your PC and is included in your backups.

## Overview

**Workshop › Overview** shows the workshop at a glance for the period you pick (this month, last month, this quarter, this year, last year or all time):

- **Made**: the things you logged with **I made this** that turned out well, and the failed attempts.
- **Machine time**: the print and cut times of what you made, from the slicer's estimate in sliced files and G-code or from CNC toolpaths.
- **Filament used**: from your materials, or the slicer's filament weight.
- **Sales** and **Profit**: from your orders.
- **Needs doing**: open orders, the **To make** list, maintenance that's due and materials running low. Click a line to go there.
- **By machine**, **Recently made** and **Best sellers**.

The sidebar shows how many things need doing.

![The Workshop overview](images/workshop-overview.png)

## Orders

Log each sale: an Etsy order, a table of keychains at a craft fair, a gift a friend paid the filament for. FabKeep works out the channel's fees, what the items cost you to make, your **profit**, and the **sales tax you owe**.

- **Adding an order:**
  - **From your library:** select the files that were sold, right-click them and choose **Add to a new order…**. Each item gets its print cost as the cost, and the price to charge on your first shop as the price. Change either if you charged something else.
  - **From the Orders page:** **New order**, then **Add from library…** or **Custom item** for something that isn't a file.
- **Sold on** picks the channel, and its fees come off the sale. **Other / direct** has no fees.
- **Sales tax:** Etsy, eBay and Amazon collect and pay sales tax for you. At craft fairs and on your own site, FabKeep shows the tax you owe at your rate from [Costs and Selling](Costs-and-Selling).
- **Optional details:** the customer, the shop's order number, the shipping the buyer paid (kept with the order but not counted as sale or profit), and a note.
- **The Orders page:**
  - Choose a period and a status, or search by customer, item or order number.
  - The cards add up the orders shown: sales, fees, costs, profit, and the **sales tax you owe**, which is the total to report when you file.
  - Change an order's status right in the list: To make → Made → Shipped → Done, or Cancelled. Cancelled orders don't count.
  - **Export** saves the orders shown as a spreadsheet (CSV) for Excel or Google Sheets.
  - **Year report** adds up a whole year. See [Year report](#year-report).
- **Invoice / receipt…** in an order, or a right-click on it in the list, makes a PDF for the customer. See [Invoices and receipts](#invoices-and-receipts).
- An item whose license is personal use only is marked, with a warning above the totals. See [Selling and licenses](#selling-and-licenses).

![The Orders page](images/orders-page.png)

![An order from a craft fair, with its fees, cost to make, profit and the sales tax owed](images/order-dialog.png)

Fees are estimates from each channel's published fees, and fixed fees count once per order. Your shop's own statements have the final word.

## Materials

Keep track of filament spools, resin, sheets of plywood or acrylic, and rolls of vinyl and HTV: what you have, what you paid, and when to buy more.

- **Add material:**
  - **What it is:** the kind, a name, the material, the brand and the colour. For filament, use the name your slicer uses, e.g. *Bambu PLA Basic Orange*.
  - **How it's counted:** for example grams, 1000 and 19.99 for a 1 kg spool, or sheets, 1 and 6.50 for a sheet of 3 mm birch.
  - **On hand now**, and **Warn me at or below**.
- **When you make something:** in **I made this…**, pick the material under **From my materials**.
  - FabKeep fills in the amount (a print's filament weight from its slicer data, or one sheet for a cut) and takes it off what's on hand.
  - Removing that entry later puts the material back.
- **+ Pack** adds a new spool or sheet. **Use…** takes some off for anything else, such as a failed print or a test cut.
- **Running low:** materials at or below their warning level go to the top of the list, and they show on the Overview.
- **Print cost:** a filament in your materials is offered in the print cost calculator, priced per kg from what you paid.
- **Export** saves the list as a spreadsheet, e.g. as a shopping list.

![The Materials page](images/materials-page.png)

### Spoolman

If you run **Spoolman**, the free filament tracker many Klipper and Bambu users keep on a Raspberry Pi or NAS, FabKeep can use it instead of typing your spools twice:
1. In **Settings › Costs & selling › Spoolman**, type its address (e.g. `http://192.168.1.20:7912`), click **Test**, then **Save**.
2. Your spools in use appear under Materials with vendor, material, colour, price and what's left. FabKeep reads them again when you open Materials.
3. When you log **I made this…** with one of these spools, the filament used is taken off in Spoolman too. Removing the entry puts it back.

Change your spools in Spoolman itself, and FabKeep follows. FabKeep only talks to the address you typed.

## Projects

Some builds are made of many parts, often spread over several folders: a Voron printer, a cosplay helmet, a board-game insert, a kit you sell. A **project** keeps them together and shows how far you've got (**Workshop › Projects**).
- **Start one:** select the parts, right-click them → **Add to a project…** → **New project…**. Add more later the same way, choosing the project from the list.
- **For each part:** set how many you **Need** and the colour, and use **−** / **+** as they come off the printer. Finished parts turn green, and the card shows e.g. *21 of 30 printed*.
- **Plan the rest…** opens the batch planner with what's still to print.

![The Projects page](images/projects-page.png)

## Batch planner

"I need 20 of these and 6 of those — how many plates, how long, and when are they done?"
- **Open it:** **Plan** on the Orders page covers everything on open orders. You can also use **Plan the rest…** in a project, or right-click files → **Plan a batch…**.
- **Each item:** set how many to make and how many fit per plate. The times come from the slicer's estimate in sliced files, or from the saved print cost.
- **Printers:** plates go to whichever printer is free first, and only to printers the model fits on. Untick a machine to leave it out.
- **Ready date:** from your printing hours per day, FabKeep shows the ready-by date and the filament needed, compared with what's on hand in Materials.
- **Put on To make**, or **Save PDF…** to print the plan.

![The batch planner](images/plan-dialog.png)

## Settings library (laser, CNC, Cricut)

Keep the settings that worked for each material with the machine, instead of on sticky notes: the power and speed that cut 3 mm birch cleanly, the feed and depth for a ¼" bit in walnut, the Cricut setting for glitter cardstock.
- **Where:** on **Printers & machines**, click **Settings** on a laser, CNC or cutter card.
- **What a setting holds:** the material and thickness, and the operation (cut, engrave, score, pocket, V-carve …). Then the machine's own values:
  - **Laser:** power %, speed, passes and line interval.
  - **CNC:** bit, feed, plunge, depth per pass, spindle speed and stepover.
  - **Cutter:** blade and material setting.
- **Where they show up:** in the details panel of a laser, CNC or vector file, for the material it was made in. In **I made this…**, typing the material brings up the matching settings, and you can save new ones in one click.

![A laser's settings library](images/settings-library.png)

## What worked

When you log **I made this…** for a sliced file, FabKeep reads the settings it was sliced with and keeps them with the entry. That covers sliced Bambu Studio, OrcaSlicer and QIDI Studio projects, and G-code from PrusaSlicer, Orca, Bambu or Cura. The settings include:
- the printer, print profile and filament;
- layer height, nozzle and temperatures;
- the bed and plate type;
- infill, walls, top and bottom layers, supports and brim.

Mark each attempt as **Turned out well** or **Failed / needs another go**. The settings of the last good print show as **What worked** at the top of the file's **Made** list. Click it to copy them, so you can print it the same way months later.

## Price list

Make a printable sheet of what you sell, for a craft-fair table, a market stall or a customer:

1. Select the models, right-click them and choose **Make a price list…**.
2. **Choose prices:** pick a shop, and each price is what to charge there to keep the print cost plus your profit. Or use the print cost with your markup, or leave prices off. **Round up to** gives shop-like prices (4.99, 4.50, 5).
3. **Adjust the items:** change names, add a short note ("glow in the dark +$2"), or type a price for files without a saved print cost.
4. **Lay it out:** 2, 3 or 4 per row, Letter or A4, with or without pictures and sizes (mm and inches).
5. **Save PDF…**, and FabKeep opens it so you can print it.

Each model's picture is [your own photo](#your-own-photo-as-the-picture) when it has one, otherwise its preview. Models whose license is personal use only are marked, and **Leave them out** takes them all off. Your title, shop line and choices are remembered for next time.

## Import from Etsy

Bring in your Etsy sales, this year's and older ones, so Orders, the overview, best sellers and the year report include them. You don't need an Etsy password or connection: Etsy lets every seller download their orders as spreadsheets, and FabKeep reads those.

1. On Etsy, open **Shop Manager › Settings › Options › Download Data**.
2. Under **Orders**, choose a year (and a month, or all of them) and download it. Then download **Order Items** for the same period. Repeat for each year you want.
3. In FabKeep, open **Workshop › Orders**, click **Import from Etsy…** and select the files. Both kinds and several years at once is fine.
4. FabKeep shows how many orders it found and how many are new, and lists **your listings** with the library file it thinks each one is, matched by name or by SKU. Check them, pick another file, or choose "not a file in my library".
5. Click **Import**.

![Importing Etsy orders](images/etsy-import.png)

What comes in:
- **The orders:** each keeps its Etsy order number, date, buyer's name, items, prices, coupons (as a discount line), variations such as colour (in the note) and the shipping paid.
- **Status:** shipped orders come in as *Shipped*, unshipped ones as *To make*.
- **Costs:** a listing linked to a file gets that file's print cost, so profit and best sellers are right.
- **Importing again:** orders already in FabKeep are skipped, and your listing matches are remembered.
- **Fees and tax:** fees are FabKeep's estimates from Etsy's published fees. Sales tax is shown as collected by Etsy. Buyers' addresses aren't imported.

## Invoices and receipts

For a custom order, a commission or a craft-fair sale, give the customer a proper invoice or receipt:

1. Open the order and click **Invoice / receipt…**, or right-click the order in the list.
2. Pick **Invoice (to be paid)** with when payment is due, or **Receipt (paid)** with how it was paid (cash, card, Venmo …). Orders that are shipped or done start as a receipt.
3. Your shop name, address and logo come from [Your workshop](Costs-and-Selling#your-workshop-name-and-logo) — change them here for one invoice if you like. The customer comes from the order.
4. Add a line at the bottom: a thank-you note, your return policy, how to pay you.
5. **Save PDF…**, and FabKeep opens it, ready to print, e-mail or text.

The PDF lists each item with its quantity, price, amount and a small picture, then the shipping and the **sales tax** as you charge it: added on top, included in your prices (shown as a note), or left off when it comes out of your price. For shops that collect sales tax themselves, like Etsy, it says so. Your details are remembered for next time.

![Making a receipt for a craft-fair order](images/invoice-dialog.png)

## Year report

At tax time, **Year report** on the Orders page adds up a whole year:
- **By month:** orders, items, sales, shipping charged, fees, cost to make, the **sales tax you owe** and profit, with totals.
- **By shop:** the same for each place you sell. Shops that collect sales tax themselves show none owed.
- **Best sellers:** what sold most.
- **Income tax:** if you set an income-tax rate in Settings › Costs & selling, how much of the profit to set aside.

Save it as a **PDF** to print or keep, or a **spreadsheet (CSV)** for Excel or your accountant. Cancelled orders don't count.

![The year report](images/year-report.png)

## Write a listing

Right-click a model and choose **Write a listing…** for a first draft of a shop listing:
- **Title:** up to 140 characters, with a counter.
- **Description:** what it is, its size in mm and inches, the material, made to order. When the license allows selling with credit, it adds "Design by …".
- **Tags:** up to 13, each up to 20 letters, which are Etsy's limits.
- **Price to ask** on each of your shops, from the print cost plus your profit, after fees.

Edit anything, then copy each part or **Copy all**. If [AI features](Optional-AI-Features) are set up, **Polish with AI** rewrites the draft from the same facts. It is told never to invent features, sizes or materials, but read it over before you post it.

![A first draft of a listing](images/listing-dialog.png)

## Your own photo as the picture

A photo of the real thing sells better than a render:
- **To use a photo:** click the small ★ on a photo in a file's **Made** log, or **Add your photo…** to pick any picture.
- **Where it shows:** on the file's tile and in lists, on price lists and on invoices. The 3D preview in the details panel stays the same.
- **To switch back:** **Use the preview**.

Photos are included in your backups.

## Selling and licenses

When a model marked **Personal use only** goes into an order, a price list or a listing, FabKeep marks it and shows a warning. It doesn't stop you, because you may have bought a commercial license or have the designer's permission. In that case, open **Designer & license › Edit** and set **Commercial use allowed**, and the warning goes away. To see everything you may not sell, use **Filters › License › personal use only**.
