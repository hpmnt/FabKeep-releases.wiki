# Workshop: orders, materials and the overview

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

Your title, shop line and choices are remembered for next time.
