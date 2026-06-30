# GDMP LP Audit — deploy package

## Repo root files (upload these to the repo root)
- index.html
- main.VBRJH7WL.js
- favicon.ico, favicon.svg, favicon-16x16.png, favicon-32x32.png, apple-touch-icon.png

## reference/ folder (not deployed — for your records)
- GDMP_LP_Audit.jsx — app source
- gdmp-lp-audit-backend.gs — paste into Apps Script (Extensions ▸ Apps Script)
- logo/icon SVGs

## Go live (10 steps)
1. Create a new GitHub repo (Public), no README/gitignore.
2. Upload index.html, main.VBRJH7WL.js, and the 5 favicon files to the repo root.
3. Confirm index.html's <script src="./main.VBRJH7WL.js"> matches the uploaded filename.
4. Commit.
5. Settings ▸ Pages ▸ Source: Deploy from a branch ▸ main ▸ /(root) ▸ Save. Wait ~2 min.
6. Open your audit spreadsheet ▸ Extensions ▸ Apps Script ▸ paste in gdmp-lp-audit-backend.gs ▸ Save.
7. Run selfTest_ once from the editor and approve the permission prompts.
8. Deploy ▸ Manage deployments ▸ Web app ▸ Execute as: Me ▸ Who has access: Anyone ▸ Deploy. Copy the /exec URL.
9. If that URL differs from the one baked into main.VBRJH7WL.js, tell Claude — the bundle needs rebuilding with the new URL.
10. Open the Pages URL, hard-refresh, run one test audit, confirm "✓ Logged to Google Sheets" and a new row in the Audits tab.
