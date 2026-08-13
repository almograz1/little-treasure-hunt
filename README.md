# Birthday troll site

One page: `index.html` — styled to closely match a real BuyMe gift-voucher
redemption page (teal confetti banner, black "BUYME ALL" gold-star card,
orange redeem button, Hebrew RTL). Shows a fake 600₪ voucher. The "אני
בבית העסק ורוצה לממש" button and the balance-check link don't actually
redeem anything — they just cycle through joke lines.

Where it's on the redemption details, right where a real voucher would
have its redemption barcode, there's a real barcode. It encodes
`https://www.youtube.com/watch?v=3jL4S4X97sQ` (Billy Joel's "Vienna",
official video) — nothing on the page says so, and it's **not clickable**,
it's only meant to be scanned with a phone's camera/barcode scanner, same
as the physical notes in the treasure hunt.

## Before she scans anything

Test the barcode with your actual scanner app tonight, not tomorrow
morning. Some scanner apps only recognize QR codes, not CODE128 — if
that's the case for whatever app/device you're using, tell me and I'll
regenerate it as a QR code instead (same disguise, same spot).

## Deploying to GitHub Pages

1. Create a **new, separate** GitHub repo (don't reuse an existing one —
   keep this out of your other projects). Use something forgettable like
   `little-treasure-hunt` rather than `vienna-surprise-birthday-gift`,
   since **GitHub Pages sites are public** — anyone with the link can see
   it, so don't put anything identifying (her name, real ticket/PNR info,
   your address) on the page itself.
2. From this folder:
   ```
   git init
   git add index.html README.md
   git commit -m "Birthday site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. In the repo settings → Pages → set source to `main` branch, root folder.
4. Your site will be live at `https://<you>.github.io/<repo>/`.
5. Generate a barcode/QR of that exact URL (any free online barcode
   generator) and print it for the last treasure hunt note.

## Notes

- Nothing here touches your SwingDataCenter repo or its git history.
