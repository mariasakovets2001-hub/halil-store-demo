# Halil OS — order demo

A clickable prototype of the Halil OS operations platform: one wholesale order moves from the client's LPO through sales, warehouse, purchasing in Türkiye, shipping, delivery, invoicing and cheque collection.

- Switch roles (client portal, sales, warehouse, purchasing TR, driver, finance, owner) and press **Next day** to move the order forward.
- An 11-step tour walks through the whole journey. AI checks and "Ask AI" answers are simulated.
- Product names, photos and HORECA prices come from halilstore.com; stock, costs, supplier quotes, clients and staff are demo data.
- State is kept in the browser (localStorage); **Reset demo** starts over.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8766
```

## Deploy

Static site, no build step. On Vercel: **Add New → Project → Import** this repository, framework preset **Other**. `vercel.json` keeps the demo out of search engines.
