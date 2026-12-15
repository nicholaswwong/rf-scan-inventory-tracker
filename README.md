# RF-Scan Inventory Tracker

Mock portfolio project. All data is invented; no employer code, branding, schemas, customers, or internal system names are used.

A small, dependency-free web app that demonstrates a warehouse scanning workflow:

- Scan (or type) a barcode to move stock between locations
- Temperature-controlled locations with in-range / out-of-range flags
- Live stock counts by SKU and location
- Scan history log (in / out / transfer)

## Run it

Open `index.html` in any browser. No build step, no server.

Try scanning `SKU-1001`, `SKU-1002`, or `SKU-1003` — or click a row to load it into the scanner.

## Why I built it

To show, in public-safe form, the kind of inventory workflow I work with day to day: RF scanning, temperature-controlled storage, and stock accuracy. The function is representative; every name, SKU, location, and reading here is fictional.

## Sanitization checklist (for porting a real tool to a portfolio version)

- [ ] Start blank and rebuild the function — don't copy a work repo and edit it down
- [ ] Rename the project, files, variables, and UI labels generically
- [ ] Replace all SKUs, locations, customers, carriers, and order IDs with invented data
- [ ] Remove internal system names, URLs, API endpoints, and credentials
- [ ] Remove comments, commit history, and screenshots that reference the employer
- [ ] Search the finished repo for the employer name and internal terms before publishing
