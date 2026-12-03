# eBay Payout Calculator

Single-page calculator for eBay.de sellers in Serbia paid out through Payoneer to a UniCredit Srbija devizni account. All amounts in euros. Includes a currency converter.

## Run it on your PC

1. Extract the archive.
2. Double-click `index.html`. It opens in your browser. No install, no server.
3. Pick your eBay category, type price and postage, and read the two routes.

Live exchange rates load automatically when you have internet. The line at the top of the page says whether rates are live or saved.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload `index.html` and `README.md` to the repository root.
3. Open Settings, then Pages.
4. Under Build and deployment pick Deploy from a branch, branch `main`, folder `/ (root)`, and save.
5. After a minute the page is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Currency converter

Type an amount, pick From and To, and use the swap button to flip them. With live rates you get extra currencies (GBP, CHF, CAD, AUD, PLN and more). Without them you get EUR, USD and RSD.

## Settings

Open "Fee settings" on the page to edit any rate or fee. "Reset to defaults" brings back the original values.

## Rates

Live rates come from open.er-api.com. If it can't be reached, the page uses saved rates from 3 Dec 2026 (1 EUR = 117.65 RSD).
