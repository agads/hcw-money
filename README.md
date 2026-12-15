# HCW Money Makers

Every OSRS Wiki money-making guide, re-priced live with **Hardcore Worlds** GE prices from the [OSRS Wiki price API](https://prices.runescape.wiki/) (`/api/v2/osrs-hc/`).

## Files

- `hcw-money-makers.html` – self-contained version (data built in). Download and open it in a browser; it fetches live HCW prices each time.
- `index.html` + `data.json` – the same page split into two files, for hosting (e.g. GitHub Pages).

## Pricing rules

- Supplies are priced at the HCW insta-buy price and drops at the HCW insta-sell price (reversed in *Offers* mode).
- Items with no HCW price use the main-game price, multiplied by the factor of the price range it falls in. Default: ×2 for 10M–100M, as-is otherwise. Ranges can be added/edited in the page (saved in your browser).
- Optionally, HCW items whose hourly use is more than a set share (default 10%) of a day's HCW volume also use the main-game price. If that hits a processing method's supplies, the whole method is priced at main-game prices so inputs and outputs match.
- Your own item prices can be set in the page and are saved in your browser.

Method list and drop rates come from the OSRS Wiki money-making guides as of the build date in `data.json`; only prices update live.

Not affiliated with Jagex or the OSRS Wiki.

## Shop selling page

`shops.html` (served at `/shops`) — buy items on the HCW GE and sell them to Martin Thwait's Lost and Found (Rogues' Den, 60% of value then −2% per sale) or the Pollnivneach general store (55% then −1% per sale). Prices load live on every refresh. Shows profit for selling 1 / 5 / 10 of each item per world, selling until unprofitable, and the best plan (each item's hourly supply spread evenly over all worlds), the best 27-item inventory per world, and a realistic per-hour figure (max 32 worlds, the HCW world count) that respects 4-hour GE buy limits and a share of daily HCW volume.

A second section lists specialty shops (from the OSRS Wiki shop data, embedded in the page) that pay at least 60% of value for items they stock, e.g. jewellery shops at 70% or Davon's Amulet Store at 100% with Karamja gloves, compared per hour with the best general store for the same item. GE prices default to buy offers.

`gear.html` (served at `/gear`) — HCW price divided by main-game price (24-hour averages, loaded live). Two tabs: **PvM items** (equipable gear plus the components and unequipable forms it comes from) and **All items** (everything that traded on HCW in the last 7 days). Both tabs use the most recent day's price for items not traded today, and the PvM tab lists PvM items with no recent trades at the bottom, unpriced, so you can type a price in. Each row has a 7- or 14-day multiplier trend; filters for slot, minimum main price, minimum HCW trades and pricier/close/cheaper; and custom prices you can type in per item (saved in your browser).

`values.html` (served at `/values`) — independent fair-value estimates for ~130 PvM items on HCW, blending a scarcity value (wage × hours to obtain × danger × demand) with a how-good value (power score 0–100, toggle between them), calibrated so the dragon warhammer (~37M) and zenyte jewellery (~23M) land on their HCW prices. Sliders for the wage and danger weight, editable hours/danger/demand per item (saved in your browser), and an optional live-price comparison.
