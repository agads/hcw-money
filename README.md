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
