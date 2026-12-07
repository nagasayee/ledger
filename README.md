# Ledger

A personal expense tracker that runs in the browser on phone and laptop. It installs to the Home Screen and works offline.

**This repo holds only the app.** It contains no data, no accounts and no tokens. Anyone who opens the page sees an empty ledger.

## Where data lives

- **On each device:** records are kept in the browser's local storage.
- **In your own private repo** (for example `ledger-data`):
  - `records.csv`, one row per record
  - `settings.json`, with accounts, categories, budgets and rules
  - `cards.json` (optional), the "Which card" guide
- **Sync:** tap **Sync now**, or let it run automatically once a week when the app opens. Each sync makes one commit.
- **Safety:** Ledger refuses to sync with a public repo.
- **Merging:** records are merged by id, and the newest edit wins. Deletions travel between devices.

## Setup

1. Turn on GitHub Pages for this repo: Settings → Pages → Deploy from branch → `main` / root.
2. Create a **private** repo for the data, for example `ledger-data`.
3. Create a fine-grained token:
   - Go to Settings → Developer settings → Fine-grained tokens.
   - Under repository access, choose only the data repo.
   - Set the permission **Contents: Read and write**.
4. Open the Pages URL, go to Manage → Sync with GitHub, and enter your username, the data repo name and the token.

The token is stored only on the device where you type it, and it is sent only to `api.github.com`. The page's Content-Security-Policy blocks requests to any other host.

## On iPhone

Open the page in Safari, then Share → **Add to Home Screen**. Use it from there. Home Screen apps keep their storage, whereas plain Safari tabs can lose site data after 7 days without a visit.
