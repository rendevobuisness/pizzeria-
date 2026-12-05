# Ordering website

Premium mobile-first ordering storefront with product categories, cart, quantities, customer details and Google Sheets order backend.

## Setup
1. Create a Google Sheet → Extensions → Apps Script.
2. Paste Code.gs, save, run setup() once and authorize.
3. In Apps Script Project Settings → Script properties, replace ADMIN_KEY with a long private key. Never put this key in public website code.
4. Deploy → New deployment → Web app; execute as Me; access Anyone.
5. Copy the Web App URL into API_URL in index.html.
6. Enable GitHub Pages: Settings → Pages → Deploy from branch → main → /(root).

Sample menu/prices are placeholders. Orders will not transmit until API_URL is configured. No online payments, delivery-fee logic or production-grade admin authentication are included. Google Apps Script quotas apply.