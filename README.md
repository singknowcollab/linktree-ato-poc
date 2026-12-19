# Linktree ATO PoC (authorized self-test)

Single-page proof of concept for an authorized security test on the account owner's own Linktree account.

## How it works

1. Open the page in a browser that is signed in to Linktree (or has a live `ciam.linktr.ee` web session).
2. The page opens a popup to `ciam.linktr.ee` and sets `window.name` to `descope-wc|<page origin>`.
3. The popup flow completes without interaction and posts the OAuth `code` back to this page (`popup_opener_origin` matches `window.name`).
4. The page redeems the code at `https://ciam.linktr.ee/v1/flow/exchange` (PKCE) and receives `sessionJwt` + `refreshJwt`.
5. The page calls `https://graph.linktr.ee/graphql` with the stolen bearer token and prints the account.

If the browser blocks the automatic popup, the first tap/click/keypress opens it.

## Webhook

Every stage is posted to the webhook as `application/x-www-form-urlencoded` with these named fields:

`event`, `stage` (`started` / `code_received` / `exchanged` / `done` / `error`), `ts`, `email`, `sub`, `code`, `exchange_status`, `graphql_status`, `currentUser`, `session_exp`, `refresh_exp`, `page_origin`, `sessionJwt`, `refreshJwt`, `error`.

## Scope

Web-only issue (ciam.linktr.ee hosted Descope login + redirect-auth popup). Not the Android app.
