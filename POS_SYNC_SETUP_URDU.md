# Beausion.pk + Niazi POS Sync / AI Setup

## Deploy
1. Upload this project to the GitHub repository connected to Beausion/Vercel.
2. Keep your existing Vercel environment variables (MONGO_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD). Never commit `.env`.
3. Add `REMOVE_BG_API_KEY` in Vercel Project Settings → Environment Variables. Obtain the key from remove.bg; AI background removal will remain unavailable until this is configured.
4. Redeploy the website.

## POS connection
1. Install the supplied Niazi POS APK.
2. Open Settings → Beausion.pk — Two-way Sync.
3. Enter `https://beausion.pk`, the same admin email/password used by the website, then Connect & Sync Products.
4. Mark products “Publish online” in POS before syncing.

## Data rules
- POS product code and quantity are not sent to the website.
- New POS-published product: website New Price = POS price; Old Price = POS price × 1.05.
- Existing website product: current website price and old price are preserved during POS sync.
- Website-only products are imported into POS with zero local quantity.
- Similar-name products are skipped and reported as possible duplicates; no automatic merge/delete.
- Sync deletes are archived, not hard-deleted. Existing website orders remain.
- Website public product pages do not expose numeric stock quantities.

## AI product images
- POS saves the original image locally and queues AI processing.
- When internet is available and the admin token is valid, it sends the image to the server-side remove.bg integration.
- POS composes a category-coloured background and replaces the displayed photo; original is retained in local storage and backup.
- AI provider charges/limits may apply. Packaging text/logo/product details are not intentionally altered, but background removal can have imperfect edges; original remains recoverable.
