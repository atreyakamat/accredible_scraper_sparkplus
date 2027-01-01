# Credential Aggregator

Paste one public Accredible certificate link and get every public credential in that person's wallet, in one list.

## What it does

- Accepts a public certificate URL from `credential.net` or `accredible.com`.
- Opens it in a headless browser, finds the holder's public wallet and collects the credential links.
- Saves them to SQLite and skips ones it already has.
- Shows a profile's credentials on a simple web page.

## Stack

Node.js, Express, Playwright (Chromium) and SQLite.

## Run it

```bash
npm install     # also downloads Chromium for Playwright
npm start       # http://localhost:3000
```

A `Dockerfile` and a `railway.toml` are included for hosting.

## API

| Method | Path | What it does |
|---|---|---|
| POST | `/api/discover` | Find the wallet behind a certificate URL |
| POST | `/api/sync` | Collect the credentials again |
| POST | `/api/toggle-sync` | Save the auto-sync setting |
| GET | `/api/credentials/:userId` | List saved credentials |
| GET | `/api/profile/:userId` | Get the saved profile |

## Limits

- It reads public pages only.
- The auto-sync setting is saved, but nothing in this repo runs a sync on a schedule yet.
