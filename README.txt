GRACE IMITATION JEWELLERY — Website prototype

Files:
- index.html: complete mobile-friendly storefront and browser-based admin demo.

Features included in prototype:
- Premium dark/gold/ivory style, store branding and logo/banner change controls
- Categories, searchable/sortable catalog
- Product create/edit/delete, price/sale price/stock, image upload or URL
- Browser-based cart and checkout demo, WhatsApp order message
- Order list/status management in admin
- Category management, coupons (demo), gallery upload
- Store contact/UPI settings, policy pages, JSON export
- Logo and banner upload

How to use:
1. Extract ZIP.
2. Upload index.html (and this README) to the repository's website root or host the folder.
3. Open the site and tap Admin.
4. Initial demo PIN: 1234. Change it in Admin > Settings.
5. Add product categories and products, upload logo and banner, configure contact information.

IMPORTANT LIMITATIONS:
This package is a front-end prototype. Data is stored in the browser's localStorage. Image uploads are stored as browser data. The demo PIN is client-side and is NOT secure. Orders and catalog are not shared across devices, do not persist to a server, and are not safe for real customer/payment data. UPI is shown as an instruction only; this does not verify payment. WhatsApp checkout is a message handoff, not a verified payment/order backend.

Before a real public shop:
- Connect secure authentication, cloud database, and durable image storage.
- Set up server-side order/payment handling and permissions.
- Replace policies with shop-reviewed terms and privacy text.
- Configure payment provider or verified UPI flow.
