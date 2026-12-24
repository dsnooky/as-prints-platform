# AS Prints Digital Printing Tools

A mobile-friendly, GitHub Pages-ready starter platform for AS Prints.

## Included working browser tools
- ID Picture Maker: upload one image, select 1x1, 2x2, passport or custom dimensions, choose a background fill, set copies, arrange on A4/Letter/4R canvas and print.
- Photo Layout Builder: upload multiple images, choose common photo sizes, paper size, gap and copies per image, then arrange and print.
- Resume Builder: enter resume information, preview and print / save as PDF.
- Document Helper: generate a basic letter layout and print / save as PDF.
- Printing Calculator: estimate totals using editable AS Prints starter rates.
- Customer Portal: capture order details and selected filenames; saves locally in the current browser.
- Order Desk: shows locally saved order requests in the same browser.

## Important current limitations
This is a functional static prototype, not yet a shared production order system:
- Customer portal does **not** upload file contents to the shop. It stores selected filenames and order details in that browser's local storage.
- Order Desk data is not shared between customers, devices or browsers.
- No customer accounts, admin authentication, online payment, cloud storage, automated notifications or live inventory are connected.
- Background selection in the ID tool places a solid color behind the image; it does not remove the photo's original background.
- Print output should be checked at 100% / Actual Size. Printer margins and browser print settings can affect final dimensions.

## Deploy to GitHub Pages
1. Create a GitHub repository, e.g. `as-prints-platform`.
2. Upload `index.html`, `styles.css`, `app.js`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will be `https://YOUR-USERNAME.github.io/as-prints-platform/`.
7. Optional: connect a custom domain in Settings → Pages after configuring DNS.

## Recommended production architecture
Keep GitHub Pages as the static frontend, and connect a backend for shared features:

- Frontend: this HTML/CSS/JS app, served by GitHub Pages.
- Backend API: Google Apps Script web app initially, or Firebase Cloud Functions.
- Database: Google Sheets for order records and price settings initially; Firestore for a larger multi-user app.
- File storage: Google Drive (via Apps Script) or Firebase Storage. Never store uploaded files as base64 in Google Sheets.
- Admin authentication: Firebase Authentication or a properly protected server-side admin endpoint. A hidden URL or front-end password is not secure.
- Notifications: email / Messenger workflow after an order is received.

### Suggested data model
**Orders**: `order_id, created_at, customer_name, contact, service, requested_pickup, notes, status, file_links, quoted_total`

**Products / Services**: `service_id, service_name, unit, unit_price, active`

**Customers**: `customer_id, name, contact, created_at`

**Order status**: `Pending → Reviewing → For payment / confirmation → In production → Ready for pickup → Completed`

## Suggested next implementation steps
1. Set the actual current AS Prints prices in the calculator.
2. Add automatic cut marks and adjustable margins to photo sheets.
3. Add a real background-removal service (requires an external API or local segmentation model).
4. Connect Google Apps Script + Drive for real customer file uploads and shared orders.
5. Add admin sign-in, order status updates and notifications.
