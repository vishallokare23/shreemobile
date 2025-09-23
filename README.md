# Shree Mobile — Website (Deliverable)

This package contains a ready-to-deploy React frontend and a tiny optional Node.js backend to accept form submissions.

## What's included
- `src/ShreeMobile.jsx` — main React single-file component (forms, PAN/banking/feedback).
- `src/index.js` — app bootstrap.
- `public/index.html` — entry html.
- `server/server.js` — optional Express server to receive form POSTs and save into `server/submissions.json`.
- `package.json` — scripts and deps.

## Quick start (frontend only)
1. Install dependencies:
   ```
   npm install
   ```
2. Start development server:
   ```
   npm start
   ```
3. Build for production:
   ```
   npm run build
   ```

## Using the optional backend
1. From project root:
   ```
   node server/server.js
   ```
   This starts a small server on port 4000 that accepts POST /api/forms and saves them locally.
2. To connect frontend to backend, update `BACKEND_ENDPOINT` in `src/ShreeMobile.jsx` to `http://localhost:4000/api/forms` (or your deployed backend URL).

## Deploying to Vercel / Netlify
- For Vercel: `vercel` CLI or connect the GitHub repository.
- For Netlify: drag-and-drop `build` folder or connect GitHub and set build command `npm run build`.

## Notes & next steps I can help with
- Wire form submissions to Google Sheets / Airtable.
- Deploy backend to Render / Railway.
- Deploy frontend to Vercel and share live link (I can guide step-by-step).