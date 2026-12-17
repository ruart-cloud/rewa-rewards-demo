# Rewa Rewards interactive demo

Open `index.html` locally. For a public preview, open repository **Settings → Pages → Deploy from a branch → demo/rewa-rewards → / (root) → Save**. Publishing from the feature branch does not merge it into `main`.

## Scenarios

- **Home** is unchanged apart from using the supplied Rewa brand asset. **Rewards** has Rewa Day, gift cards, airline miles, discount codes, and Earn Rewa Points.
- **Earn**: pick a merchant, go to its real storefront, simulate a purchase and then affiliate approval. Visits alone do not award points. In `stores`, only replace a null `affiliateUrl` with an approved tracking URL. The example rates are not commercial terms.
- **Gift cards**: try Amazon.ae, noon, Carrefour UAE or Sharaf DG. No Merit API or live issuance. **Airline miles**: link or unlink a masked test loyalty account, preview the points-to-miles quote, and simulate the transfer. No OAuth, passwords or real loyalty account details.
- **Discount codes**: unlock a mock code (500 points), then find it in Wallet and go to the store. Confirming use after opening the store awards 10 demo points once per issued code. A production bonus requires actual redemption or affiliate verification, not self-reporting alone.
- **Resident Drops**: apply points, explicitly confirm the pre-filled fictional tenant delivery address, then confirm the simulated charge to a masked saved card. The address is deliberately read-only and shipping is excluded from the discount. The sample rate is 100 points per AED, up to 30% of the product price. No real cards, addresses, fulfilment or payments.
- **Account** provides reset, upcoming event, sold-out and low-balance scenarios. Demo state stays in the current browser.

## Check

Run `node check.mjs` in this folder. The checks simulate UI actions and validate rendering output, state transitions and guardrails; they are not live partner or browser visual regression tests. The user-supplied Rewa wordmark and its R symbol and the retail site icons are embedded so the static demo needs no assets or API calls to load. Merchant marks identify illustrative examples and do not imply endorsement or integration.

## Rewa Day before opening

From Account, choose **Before Rewa Day**, then open a gift in Rewards. The card displays the limited allocation, opening time and point cost. Save one preferred gift, optionally save a demo reminder, or remove or replace the preference. This does not reserve stock or spend points. Use **Account → Rewa Day open** to see the normal claim path with the preference still recorded. The preference is local to this browser; no notification is sent. Production demand reporting should aggregate unique preferences by edition and gift across signed-in residents, and report aggregate counts rather than names to merchants.
