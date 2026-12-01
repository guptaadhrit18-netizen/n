# Fieldwork — sports gear discovery prototype

A responsive, static product-discovery and retailer-comparison prototype. It is intentionally **not a store**: there is no cart, checkout, inventory, order processing, or claim that Fieldwork sells or ships products. Selecting a product opens five retailer search destinations; the price text itself is not a link, and the customer chooses an explicit **Visit retailer** button to continue on the retailer's website.

## Run locally

Open `index.html` in a current browser, or serve this directory with any static web host. No build step or external JavaScript dependencies are required.

## Important demo limitations

- Product catalog, product prices, and retailer offer prices are sample data for interface demonstration. They are **not live quotes** and should not be advertised as current, verified, or the actual best price. The example retailer destinations search for a product; they do not guarantee that the exact item, size, seller, or price is available.
- Stock chart values are fictional illustrative index values, not real market history or investment data. Replace them with data from a properly licensed market-data provider and show source, timestamp, currency, and appropriate disclosures before publishing real market charts.
- Retailer buttons are ordinary search links, not affiliate tracking links. If you add affiliate tracking later, apply for each program, use its approved link format, disclose the relationship clearly, and follow the program's terms. Never claim an affiliate relationship that does not exist.
- Prices and availability can change. A production comparison service needs reliable retailer feeds/APIs or another permitted data source, scheduled refreshes, clear timestamps, and a way to handle unavailable/out-of-stock listings.

## Customization and deployment

Edit the product catalog, retailers, or sample chart data in the script near the bottom of `index.html`. Deploy the file to GitHub Pages or another static host. This repository did not contain an existing application, so this is a fresh, self-contained prototype; it cannot preserve or repair code from a previous deployment that was not present here. Test the deployed URL on mobile and desktop, including product cards, keyboard activation, retailer destinations, and modal close behavior.
