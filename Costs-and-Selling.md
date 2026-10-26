# Costs and Selling

FabKeep works out what each print costs you and — if you sell what you make — what to charge on each place you sell, after that shop's fees and with sales tax handled. Set it up once (the setup walkthrough has a **Costs & selling** step, or **Settings › Costs & selling**); every print in your library then uses it.

## Your workshop: name and logo

Give your workshop or shop its name once, in **Settings › Costs & selling › Your workshop** (the setup asks for it too):
- **Name**, e.g. *Prairie Print Shop*, or your own name. It also replaces "Workshop" in the sidebar.
- **Contact lines** (optional): address, e-mail, website, your Etsy shop.
- **Logo** (optional): a PNG with a transparent background looks best.

They're filled in on invoices and receipts, price lists, the year report and production plans ("Prairie Print Shop — Year report 2026"), listings ("Made to order at …") and the credits of shared zips. You can still change them on a single invoice or price list. They're included in backups.

## What a print costs

Select a 3D-print file and click **Calculate** under **Print cost** in the details panel (or right-click → **Print cost…**):

| Part | How it's worked out |
| --- | --- |
| **Filament** | weight × price per kg (from your slicer's filament profile, or what you typed last time) |
| **Electricity** | print time × the printer's power while printing × your price per kWh |
| **Machine wear** | the printer's price ÷ its lifetime in print hours (a $1,200 printer that lasts 6,000 hours costs $0.20 per hour) |
| **Failed prints** | with a 10 % failure rate, on average 1.11 tries are needed for one good print — every print carries a share of the failed ones |
| **Your time** | the minutes you spend on the print yourself (slicing, starting it, cleanup, packing) × your rate per hour. Only hands-on time counts, not the hours the printer runs by itself: 15 minutes at $22.50/h adds $5.63 |

**Print time and weight** fill in by themselves from sliced files: printer G-code and sliced Bambu Studio / OrcaSlicer projects (`.gcode.3mf`, or a project saved after slicing). For other files, slice them and copy the time and weight from your slicer.

**Your time**: set your rate per hour and your usual hands-on minutes per print in **Settings › Costs & selling**, and change the minutes for one file in its print cost. Most makers selling handmade items count $15–25 an hour.

**Your printers' numbers** — power while printing (most printers average 100–150 W), what you paid and how many print hours you expect — are kept with each printer (its **Edit** dialog, **Running costs**).

## What to charge

Under each print's cost, **What to charge** shows a line for every place you sell: the price to ask, that shop's fees, how sales tax is handled, and what you keep (your cost plus your profit).

| Where | Fees FabKeep uses (US) | Sales tax |
| --- | --- | --- |
| **Etsy** | $0.20 listing + 6.5 % transaction + 3 % + $0.25 payment processing; optionally the 15 % Offsite Ads fee | collected by Etsy |
| **eBay** | 13.6 % final value fee + $0.40 per order ($0.30 up to $10) | collected by eBay |
| **Amazon Handmade** | 15 % referral fee, at least $1.00 | collected by Amazon |
| **Own website (Shopify)** | 2.9 % + $0.30 | you collect it |
| **PayPal** | 3.49 % + $0.49 | you collect it |
| **Craft fair (Square)** | 2.6 % + $0.15 | you collect it |
| **Cash** | none | you collect it |

- **Marketplaces** (Etsy, eBay, Amazon) collect sales tax from the buyer — at the buyer's rate — and pay it to the state for you, so it never counts as your cost.
- **In person and on your own site** you pay the sales tax to the state yourself. In **Settings › Costs & selling**, choose how:
  - **Comes out of my price** (the default): you charge the price shown and don't add tax, so the tax is paid out of your money. The print cost shows the tax and your **profit after sales tax**.
  - **Is in my price tags**: the tag is raised so the tax fits inside it and you still keep your profit.
  - **Is added on top**: the buyer pays the tax at checkout.
- Optional: put a share of each profit aside for **income tax** (e.g. 25–30 % for federal and state income tax and self-employment tax); *You keep* is then after that.
- **Shipping** isn't included — charge it at checkout.

**Example**: a print costs $3.46, and you want 50 % profit, so you need to keep $5.19.
- **On Etsy**, charge **$6.25**. The fees are $1.06, and Etsy collects the sales tax.
- **At a craft fair**, charge about **$5.48**. With the default choice, the 8.95 % sales tax (about $0.49) is paid out of that price, which lowers your profit. The print cost shows exactly how much.

## Logging sales and making price lists

- **Orders**: log what you actually sold (right-click the files → **Add to a new order…**). FabKeep takes off the channel's fees and your costs, shows your profit, and adds up the sales tax you owe for each period, ready for your sales-tax return. See [Workshop › Orders](Workshop#orders).
- **Price list**: right-click models → **Make a price list…** for a printable PDF with the price to charge at a craft fair or in your shop. See [Workshop › Price list](Workshop#price-list).
- **Real filament prices**: filament you keep under **Materials** is priced from what you paid. See [Workshop › Materials](Workshop#materials).
- **Import from Etsy**: your Etsy orders, current and old, from the spreadsheets Etsy lets you download. See [Workshop › Import from Etsy](Workshop#import-from-etsy).
- **Invoices and receipts**: a PDF for the customer from any order. See [Workshop › Invoices and receipts](Workshop#invoices-and-receipts).
- **Year report**: the year's sales, fees, costs, sales tax owed and profit, month by month, as a PDF or spreadsheet. See [Workshop › Year report](Workshop#year-report).
- **Listings**: a title, description and tags for Etsy or your shop, with the price to ask. See [Workshop › Write a listing](Workshop#write-a-listing).

## Sales tax for your location

- **United States** — enter your ZIP code once.
  - In the states that publish official rate files for free — the *Streamlined Sales Tax* states: Arkansas, Georgia, Indiana, Iowa, Kansas, Kentucky, Michigan, Minnesota, Nebraska, Nevada, New Jersey, North Carolina, North Dakota, Ohio, Oklahoma, Rhode Island, South Dakota, Tennessee, Utah, Vermont, Washington, West Virginia, Wisconsin and Wyoming — FabKeep fills in the **state, county, city and special district** rates from those files and keeps them up to date by itself (checked every week; the states publish new files every quarter).
  - If your ZIP code covers more than one tax area (inside a town's limits and outside them), you pick yours once.
  - In other states (e.g. Texas, California, New York, Florida) the state rate is filled in for you; type your county, city and district rates (from your sales tax permit or your state's tax agency).
- **Other countries** — VAT / GST is filled in automatically (in Canada with your province's tax); add any other local tax by hand.

*Example:* ZIP 73951 is Tyrone, Texas County, Oklahoma — inside Tyrone's town limits 4.5 % (Oklahoma) + 1.45 % (Texas County) + 3 % (Tyrone) = 8.95 %; outside them 5.95 %.

## Always up to date

Shop fees and VAT / GST rates come from FabKeep's rates file, which FabKeep checks once a day; US local rates come straight from the official state files. When a fee or a rate changes, every price in your library follows — nothing to type, no update needed.

> FabKeep shows what the published rates and fees say; it isn't tax advice. Your sales tax permit and each shop's own fee page have the final word.
