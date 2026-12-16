# Kelo In-App Price Check

Does a subscription cost more when you buy it inside the iPhone app than on the company's website? This dataset holds the two prices side by side, plan by plan, with the date each one was read and the page it came from.

It is published by [Kelo](https://trykelo.app/), an iPhone app for tracking subscriptions and bills. Kelo sells none of these subscriptions, and none of these companies paid for or reviewed the check.

## What it found

**United States, 9 October 2026.** 22 subscriptions, 66 plans. 19 of the 22 cost the same in the iOS app and on the web, give or take a cent of rounding. Three cost far more in the iPhone app: X Premium 37% more, YouTube Premium 31% more and Claude Max 25% more.
Full write-up: [Do subscriptions cost more on iPhone?](https://trykelo.app/blog/iphone-subscription-prices/)

**Spain, 9 October 2026.** 16 subscriptions, 45 plans. 12 of the 16 cost the same either way. YouTube Premium cost 31% more in the app and Claude Max 38% more.
Full write-up, in Spanish: [¿Cuestan más las suscripciones en el iPhone?](https://trykelo.app/es/blog/precio-suscripciones-iphone/)

These are dated snapshots. Prices change, so check the date in each row before you rely on it. Later readings of single services are on [the Kelo blog](https://trykelo.app/blog/), each with its own date.

## Files

| File | Market | Rows |
|---|---|---|
| [`data/iphone-subscription-prices-us-2026-10-09.csv`](data/iphone-subscription-prices-us-2026-10-09.csv) | United States, US dollars | 66 |
| [`data/precios-suscripciones-iphone-es-2026-10-09.csv`](data/precios-suscripciones-iphone-es-2026-10-09.csv) | Spain, euros | 45 |

## Columns

| Column | Meaning |
|---|---|
| `service` | The subscription service |
| `plan` | Plan name, as both sides call it |
| `period` | `monthly` or `annual` |
| `app_store_price_usd` / `app_store_price_eur` | In-app price listed on the app's App Store page for that market |
| `web_price_usd` / `web_price_eur_vat_incl` | Price on the company's own website. In the Spanish file it includes VAT |
| `difference_pct` | How much more the in-app price is, as a percentage of the web price |
| `app_store_checked` | Date the App Store price was read |
| `web_checked` | Date the web price was read |
| `web_source` | The page the web price was read from |
| `note` | Spanish file only: how a price was derived, for example VAT added to a price shown without it |

## Method

- **In-app price.** The In-App Purchases section of each app's App Store page for that market, which Apple publishes without an account.
- **Web price.** The company's official pricing or help page, read without an account. No third-party sites. Some pricing pages show prices for the reader's location; for those US plans the file keeps a reading taken from a US connection, and its date is in `web_checked`.
- **Pairs.** A row exists only when the plan name and the billing period match on both sides. Trials, introductory prices and student or regional discounts are left out.
- **Left out.** Services that do not publish a web price without an account, that block automated reading, or that sell different plans on each side. The two write-ups list them by name.

## Reuse

The data is free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit it as "Kelo In-App Price Check" with a link to https://trykelo.app/blog/iphone-subscription-prices/.

Found a price that is wrong or out of date? Open an issue with the page that shows the current price.
