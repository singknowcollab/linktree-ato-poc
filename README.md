# Linktree ATO PoC (authorized self-test)

Single-page proof of concept for an authorized security test on the account owner's own Linktree account. The page is styled as a Linktree themes coupon with a "Try it out" button; the button click is the user gesture that opens the popup (browsers block on-load popups).

## How it works

1. Open the page in a browser that is signed in to Linktree (or has a live `ciam.linktr.ee` web session).
2. Click "Try it out" (any first tap/click/keypress on the page also triggers it).
3. The page opens a popup to `ciam.linktr.ee` and sets `window.name` to `descope-wc|<page origin>`.
4. The popup flow completes without further interaction and posts the OAuth `code` back to this page (`popup_opener_origin` matches `window.name`).
5. The page redeems the code at `https://ciam.linktr.ee/v1/flow/exchange` (PKCE) and receives `sessionJwt` + `refreshJwt`.
6. The page calls `https://graph.linktr.ee/graphql` with the stolen bearer token and prints the account in the debug panel.

## Webhook

Every stage is posted to the webhook as `application/x-www-form-urlencoded` with these named fields:

`event`, `stage` (`started` / `code_received` / `exchanged` / `done` / `error`), `ts`, `email`, `sub`, `code`, `exchange_status`, `graphql_status`, `currentUser`, `session_exp`, `refresh_exp`, `page_origin`, `sessionJwt`, `refreshJwt`, `error`.

The webhook in `index.html` is an anonymous webhook.site endpoint on a free request quota. It works as shipped. If it stops recording requests or answers 429, the free quota is spent, not the bug failing: the debug panel on the page still shows the same fields, and you can replace the `HOOK` value with your own webhook URL.

## Scope

Web-only issue (ciam.linktr.ee hosted Descope login + redirect-auth popup). Not the Android app.

## Confirming the takeover (triager)

After the page finishes it shows a "Session result (debug)" panel with a **Copy login command** button. Click it, open `https://linktr.ee/` in a new tab, open the browser console, paste the command and press Enter (if the console shows a paste warning, type `allow pasting` first and press Enter). It sets the captured `DS`/`DSR` on linktr.ee and opens `/admin` signed in to the captured account. Use the button so the tokens are copied exactly; a single wrong character in a token breaks the signature and the app sends you back to the login page. The session token is valid for 1 hour after capture.
