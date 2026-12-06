# Dash Market Inventory (testnet)

Test builds of **Dash Market Inventory**, an Android app for Dash Market / Yappr shop owners on Dash Platform **testnet**. It lets you:
- sign in with your shop owner's identity (DashPay "Sign in with Dash", or an identity with a HIGH/CRITICAL authentication key);
- load your shop's listings and variants;
- edit price, SKU and stock (per listing, per variant, or for all variants at once);
- activate, pause or delete listings;
- push everything with one Save button, with a review step and a result for every listing as soon as Dash confirms it;
- see a history of the saves made from the app (what changed and whether it was saved).

Price fields accept `.99`, `$.99`, `0.99` or `5.`.

**Sign in with Dash** uses DashPay's App Connect link, `dashpay://connect?v=2&n=t&r=…`. The **Open Dash wallet** button opens it in DashPay on the same phone. The QR code and **Copy sign-in link** carry the same link. It needs a DashPay testnet build that handles `dashpay://connect` (11.9.2 or newer). A small **Try older link** button opens the earlier `dash-key:` form of the same request.

Download the APK from the Releases page. It is debug-signed: allow installs from unknown sources.
Testnet only. Saving publishes document updates to Dash Platform testnet and uses Platform credits.

**Mainnet and testnet DashPay on one phone:** the app opens wallet links (sign-in) in DashPay Testnet by package name: `hashengineering.darkcoin.wallet_test`, then `org.dash.dashpay.testnet`. The mainnet DashPay refuses testnet requests with "QR network does not match wallet network", so it never gets them. If no DashPay Testnet is installed, Android shows an app chooser. Pick DashPay Testnet there.

## License

Released under the MIT License, see [LICENSE](LICENSE).
