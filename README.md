# Food Ordering UI

A browser-based food catalog and cart prototype built with HTML, CSS, and vanilla JavaScript. It presents dishes from several cuisines and supports adding items, changing quantities, and calculating cart totals entirely in the browser.

## Features

- Menu data for American, Chinese, Japanese, Korean, Mexican, and Thai dishes
- Category selection and generated food cards
- Add-to-cart interaction
- Duplicate-item prevention on initial add
- Increase and decrease item quantity
- Item count and total-price calculation
- Responsive desktop/mobile cart layout
- Address prompt interface

## Run locally

No build step is required:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Structure

```text
index.html   # catalog and cart interface
index.css    # responsive styling
index.js     # rendering, filtering, cart state, and totals
fooditem.js  # food catalog data
images/      # dish and interface imagery
```

## Project scope

This is a frontend prototype. Cart state exists only in memory and is lost on refresh. The project does not include user accounts, a restaurant backend, inventory, real address validation, checkout, order submission, payments, or delivery tracking.

## Assets and licensing

Food images were collected for a historical learning project and do not have consolidated source/license documentation. Confirm rights before reuse. No repository-wide license is currently included.
