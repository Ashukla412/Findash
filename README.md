# SalesDeck React v1.1

Browser-first React + Vite finance operations dashboard for deals, invoices, payments, expenses, AR tracking, mailers, and controls.

## What changed in v1.1

- Kept the app fully browser-based for now.
- Added a schema/versioned storage layer so future changes do not break old browser data.
- Added `attachments` to the data model for future file metadata.
- Added a browser-first data gateway in `src/services/storage.js`; this is the place to swap local storage with Supabase later.
- Added `src/services/supabaseRepository.example.js` as the future Supabase adapter pattern.
- Added `supabase_schema_draft.sql` as a starting database schema.
- Added a working Comments Hub flow with Add Comment, search, and audit trail logging.
- Added browser storage status in the app header.
- Added attachments to export options.
- Updated package scripts to run Vite directly, which avoids broken `.bin` issues in some extracted zip folders.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

## Build

```bash
npm run build
npm run preview
```

## Current storage model

This version still uses browser `localStorage`.

That means data is stored only in the browser/profile/device where the app is opened. Use the Backup button regularly to export JSON.

## Supabase migration path

Do not rewrite screens later. Instead:

1. Keep UI components calling shared gateway/repository functions.
2. Create Supabase tables using `supabase_schema_draft.sql` after review.
3. Add proper Supabase Auth and roles.
4. Replace browser persistence inside `src/services/storage.js` or introduce the adapter pattern shown in `src/services/supabaseRepository.example.js`.
5. Move writes from full database save to table-level upserts.

## Mailers

The Mailers page currently opens reminder emails through `mailto:` and logs the event. For direct app-based sending later, connect Microsoft Graph, Gmail API, SendGrid, or Supabase Edge Functions.
