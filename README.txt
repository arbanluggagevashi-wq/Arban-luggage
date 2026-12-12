ARBAN LUGGAGE — SHARED CLOUD WEBSITE (Cloudflare Worker + D1 + R2)

THIS VERSION FIXES THE MULTI-MOBILE ISSUE. Products/settings are stored in Cloudflare D1; photos are stored in Cloudflare R2. Visitors on every phone read the same online catalogue.

FILES
- index.html / style.css / app.js: customer website
- admin.html / admin.js: secure admin login and gallery upload
- worker.js: API + authentication
- schema.sql: database tables
- wrangler.toml: Cloudflare configuration (add your D1 database ID)
- assets/arban-logo.png: Arban logo

IMPORTANT
This is a Cloudflare Worker project, not a static-only Pages ZIP. It needs one-time Cloudflare setup and deployment. Do not upload only the HTML files as static assets; the API will not work without Worker + D1 + R2 bindings.

SETUP (computer/Cloudflare Wrangler)
1. Create a D1 database named arban-luggage-db. Copy its database ID into wrangler.toml where it says PASTE_D1_DATABASE_ID_HERE.
2. Create an R2 bucket named arban-luggage-images.
3. Run: npx wrangler d1 execute arban-luggage-db --remote --file=schema.sql
4. In this folder run: npm install -D wrangler
5. Set secrets: npx wrangler secret put ADMIN_PASSWORD (choose a strong private password); npx wrangler secret put SESSION_SECRET (enter a long random secret, at least 32 characters). Username is admin.
6. Deploy: npx wrangler deploy
7. Open the workers.dev URL. Admin: /admin.html. Customer site: /.
8. Login with username admin and the ADMIN_PASSWORD you set. Change password later inside Admin; changed password is stored hashed in D1.

PHOTOS
Choose photos from mobile Gallery. Each image is compressed and uploaded to R2; product records store public Worker image paths. Limit: 8 photos/product, 5 MB per uploaded image after compression.

PRODUCTS ALREADY ENTERED ON THE OLD LOCAL-ONLY VERSION
The earlier ZIP saved products only inside that one browser. Export its Download backup JSON before switching. This version includes backup import; after deployment, log in and import that JSON to copy the products into the shared database.

CONTACTS PRE-FILLED: 9752730764 and 9082701465. Edit in Admin.
