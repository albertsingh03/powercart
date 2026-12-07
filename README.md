# Power Cart

A recurring-purchase inventory tracker. It answers one question: what am I about to run out of, and when should I reorder?

## The problem

Household and personal-care staples run out at inconvenient times, and shopping from memory means both missed items and over-buying. Spreadsheets do not know how fast something is used or when a pack was opened.

## Approach

- Keep a compact inventory list with stock actions that take one tap.
- Estimate days remaining from a daily-use figure you supply, adjusted for batch dates and after-opening limits.
- Build the shopping list automatically from low-stock and pinned items.
- Make entry fast: product-name and barcode lookup, manual entry, duplicate protection, undo and purchase history.
- Accept receipt photos for reference and hand updates over from Siri Shortcuts for review before they apply.

## Engineering notes

- React and Vinext on the front end; Cloudflare Workers with D1 (user-scoped records) and R2 (receipt files) behind it.
- Every record is scoped to its owner. Production sign-in comes from the hosting platform; an unrelated host needs its own authentication layer, and client-supplied identity headers must not be trusted.
- Schema changes are numbered migrations in `drizzle/`.

## Status and limits

Personal-use prototype. Usage is a manual daily average, not a learned model. Receipt item extraction, background price monitoring and Apple Reminders sync are not built. Product lookup coverage varies, especially for health and personal-care items.

This public snapshot contains generic sample products only. It excludes personal inventory, purchase records, receipts and credentials. Pushing this repository does not deploy anything.

## Development

Node 22.13+ and the pnpm version declared in `package.json`. Production needs configured D1 and R2 bindings and migrations applied; an empty clone is not a running service.
