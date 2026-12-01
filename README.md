# SPORTSPOT

A responsive sports-gear discovery and retailer-comparison prototype, based on the provided marketplace-style reference. It is **not a store**: SPORTSPOT has no cart, checkout, payment collection, inventory, order processing, or product fulfillment.

## Run and deploy

Open `index.html` in a current browser, or host it as a static site (for example, GitHub Pages). There is no build step or external JavaScript dependency.

## Demo data and retailer links

- Product and retailer prices are clearly labeled **sample only**; they are not current, verified prices or claims about the best deal. Each retailer button searches that retailer for the product name. Confirm the exact model, size, seller, stock, price, shipping, and return conditions on the retailer website.
- Retailer links open in the **same tab**. This avoids common new-tab/popup-blocker failures and keeps navigation initiated directly by the user's click. Links are normal anchors with their destination set before clicking; no popup script is used.
- Listings and stock-chart points are demonstration data. The stock chart is fictional, not historical or live market data. Before using live market information, connect a properly licensed data provider and show its source and timestamp.
- Retailer links in this prototype are ordinary search links, not affiliate tracking links. If affiliate links are added later, join each program, use its approved format, disclose the relationship clearly, and follow its terms.

## Reference-source repair notes

The supplied SPORTSPOT reference had a JavaScript syntax error in the product catalog: the first catalog segment was closed before products 17–36, leaving subsequent objects outside the array. That stops the browser from parsing the script, so product cards, search, and retailer controls never initialize. The implementation here uses a valid product array and click handlers, makes the featured/advertised hero product open the same comparison panel, and uses same-tab retailer anchors to avoid popup-blocker issues. Missing product images in the reference are replaced with local inline SVG illustrations, so broken external image requests cannot leave blank product cards.
