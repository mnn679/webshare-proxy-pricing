# Webshare proxy pricing: what $2.99, $6.00 and $3.50/GB actually buy, which tier fits your volume, and whether yearly billing pays off (full plan table)

Webshare's entry prices are **$2.99 a month for 100 shared datacenter proxies**, **$6.00 a month for 20 shared static residential proxies**, **$3.50 per GB for rotating residential traffic**, and **$0 a month for 10 datacenter proxies plus 1 GB of bandwidth**. Those four numbers answer most of what people search for.

The part that decides your actual bill is buried deeper. Every plan is sold in fixed sizes, so your real cost per unit depends on which tier you're pushed into, and the yearly discount displays two different numbers depending on where you look. Below: the full plan table, every ladder calculated out, the annual billing discrepancy, and the charges that sit outside the price cards.

> **Quick pick**
> - Testing a script or scraping a few public pages: the free plan gives 10 shared datacenter proxies and 1 GB a month, no card, no expiry.
> - Running a scraper in production on a small budget: 100 shared datacenter proxies at $2.99, or 1,000 at $26.91.
> - Need fixed IPs that look like home connections: shared static residential, $6.00 for 20 proxies.
> - Rotating residential only makes sense from 10 GB up. At 1 GB you pay $3.50/GB for the same pool everyone else buys at $1.40–$2.45.
>
> 👉 [Compare every Webshare plan on the official pricing page](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## Two billing units, and why 1 GB costs more than 100 proxies

Datacenter and static residential plans are billed per proxy per month. Rotating residential is billed per gigabyte.

A shared datacenter IP gets resold to many customers at once, which is why 100 of them cost $2.99. A residential gigabyte is routed through somebody's home connection and billed by traffic volume, which is why a single gigabyte costs more than a hundred datacenter IPs. The two numbers aren't comparable and the price page doesn't try to make them comparable.

One detail that trips people up: the **250 GB is per plan, not per proxy**. Buying 1,000 shared datacenter proxies does not give you 250 TB of traffic. You get 250 GB total across all of them, and the plans scale that up to unlimited under the fair usage policy, where Webshare guarantees at least 10 TB before speeds can drop, potentially as low as 10 Kbps.

## Every Webshare plan side by side

| Plan | Priced by | Starts at | Lowest unit price | Bandwidth included | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | Free tier | $0 | $0 | 1 GB/mo | [Free plan](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Shared datacenter | Per proxy, monthly or yearly | $2.99 / 100 proxies | $0.0179/proxy at 60,000 | 250 GB – unlimited | [Shared datacenter](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8) |
| Private datacenter | Per proxy, monthly | $18.52 / 25 proxies | $0.741/proxy (2 users per IP) | 250 GB | [Private datacenter](https://www.webshare.io/private-datacenter-proxy?referral_code=ojw9i0sq22m8) |
| Dedicated datacenter | Per proxy, monthly | $26.60 / 20 proxies | $1.33/proxy (IPs yours alone) | 250 GB | [Dedicated datacenter](https://www.webshare.io/dedicated-datacenter-proxy?referral_code=ojw9i0sq22m8) |
| Shared static residential | Per proxy, monthly or yearly | $6.00 / 20 proxies | $0.225/proxy at 10,000 | 250 GB | [Static residential](https://www.webshare.io/static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Private static residential | Per proxy, monthly | $23.16 / 25 proxies | $0.926/proxy | 250 GB | [Private static residential](https://www.webshare.io/private-static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Dedicated static residential | Per proxy, monthly | $42.00 / 20 proxies | $2.10/proxy (IPs yours alone) | 250 GB | [Dedicated static residential](https://www.webshare.io/dedicated-static-residential-proxy?referral_code=ojw9i0sq22m8) |
| Rotating residential | Per GB, monthly or yearly | $3.50 / 1 GB | $1.40/GB at 3,000 GB | Metered by GB | [Rotating residential](https://www.webshare.io/residential-proxy?referral_code=ojw9i0sq22m8) |

The jump from shared to private to dedicated is about how many other customers touch the same IP. Shared datacenter proxies are the cheapest line in the catalog and the one most people actually need. Private datacenter caps each IP at two users. Dedicated gives you the address alone, at roughly 45x the per-proxy price of the 60,000-proxy shared tier, which is a hard sell unless a specific target is blocking shared ranges.

## Shared datacenter proxies: the ladder ends at $0.0179

Ten tiers, all monthly, with the discount calculated against the $0.0299 list rate rather than against the previous tier.

| Proxies | Per proxy | Monthly total | Discount |
| --- | --- | --- | --- |
| 500 | $0.0284 | $14.20 (list $14.95) | 5% |
| 1,000 | $0.0269 | $26.91 (list $29.90) | 10% |
| 2,500 | $0.0254 | $63.54 (list $74.75) | 15% |
| 5,000 | $0.0239 | $119.60 (list $149.50) | 20% |
| 10,000 | $0.0224 | $224.25 (list $299.00) | 25% |
| 15,000 | $0.0209 | $313.95 (list $448.50) | 30% |
| 25,000 | $0.0209 | $523.25 (list $747.50) | 30% |
| 40,000 | $0.0194 | $777.40 (list $1,196.00) | 35% |
| 60,000 | $0.0179 | $1,076.40 (list $1,794.00) | 40% |
| 100,000 | $0.0179 | $1,794.00 (list $2,990.00) | 40% |

Two things worth noticing. The 15,000 and 25,000 tiers carry the same per-proxy price, so there's no reason to sit at 15,000 if you expect to grow. And the 60,000 and 100,000 tiers also share a rate, which means going past 60,000 costs you exactly $0.0179 per extra proxy and nothing less.

The plans include 500 to 3,000 threads, HTTP and SOCKS5 endpoints, 50+ countries, and a claimed 99.98% uptime.

## Static residential: $0.30 holds until 250 proxies

Static residential IPs are registered to consumer ISPs, so they look like home connections while staying fixed across sessions. Minimum order is 20.

| Proxies | Per proxy | Monthly total |
| --- | --- | --- |
| 20 / 50 / 75 / 100 / 250 | $0.30 | $6.00 to $75.00 |
| 500 | $0.285 | $142.50 |
| 1,000 | $0.27 | $270.00 |
| 2,000 | $0.255 | $510.00 |
| 3,000 | $0.24 | $720.00 |
| 5,000 | $0.24 | $1,200.00 |
| 10,000 | $0.225 | $2,250.00 |

The flat stretch at the bottom is the useful part. You can buy anywhere from 20 to 250 proxies without losing volume pricing, so a 60-proxy order is billed at the same $0.30 as a 250-proxy order, just at $18.00 instead of $75.00. Price per IP only improves once you pass 500.

The dedicated static tier carries a 30% premium for "high quality IPs": 20 dedicated static residential proxies go from $42.00 to $54.60 with that option on.

## Rotating residential: the tier cliff that sets your real per-GB price

| Plan | Per GB | Monthly total |
| --- | --- | --- |
| 1 GB | $3.50 | $3.50 |
| 10 GB | $2.75 | $27.50 |
| 50 GB | $2.45 | $122.50 |
| 1,000 GB | $1.50 | $1,500.00 |
| 3,000 GB | $1.40 | $4,200.00 |

The $4,200 figure is the top of the residential ladder, and it matches the "Price: $3.50–4,200.00" line in the pricing page's product details. The "$1.40 per GB" headline only exists at that 3,000 GB plan. Webshare's pool is advertised at 80M+ residential IPs across 195 countries with country, state, city, ZIP and ASN targeting.

Here's the part the comparison tables leave out. **Plans come in fixed sizes, so you buy the nearest tier above your usage and eat the difference.**

A team that needs 30 GB a month can't buy 30 GB. The 10 GB plan is too small, so the order is 50 GB at $122.50, with 20 GB left unused (Webshare doesn't publish whether unused gigabytes roll over, so ask support before relying on it). That works out to **$4.08 per GB actually consumed**, not the $2.45 on the price card. At 30 GB, similar gaps push the effective rate well above every advertised number until you're buying hundreds of gigabytes.

The same arithmetic applies to proxy counts: 600 shared datacenter proxies means paying for the 1,000-proxy tier at $26.91, an effective $0.045 per proxy you actually use.

One more limitation to check before buying: some residential targets open only after a short KYC identity check.

👉 [See the current rotating residential tiers and per-GB rates](https://www.webshare.io/residential-proxy?referral_code=ojw9i0sq22m8)

## The yearly discount shows two different numbers

Webshare's billing toggle, its help center and its pricing API all describe yearly billing as 30% off. The cards for shared datacenter and shared static residential work out closer to 33%. Pull the actual figures and the gap is visible:

| Plan | Monthly | Yearly card | Yearly total per pricing API |
| --- | --- | --- | --- |
| 100 shared datacenter | $2.99/mo | $1.99/mo | $25.12/yr ($2.09/mo) |
| 100 shared static residential | $30.00/mo | $20.01/mo | $252.00/yr ($21.00/mo) |
| 1 GB rotating residential | $3.50/mo | $2.45/mo | $29.40/yr ($2.45/mo) |

Rotating residential is consistent at 30% in both places. The two per-proxy products aren't: the card says $1.99, the API says $2.09, and a 50 GB residential plan billed yearly comes to $1,029 against $1,470 across twelve monthly payments, which is 30%.

I can't tell you which number checkout charges, because that only shows up at payment. Assume the higher one when you budget and treat anything better as a bonus.

While you're on that page, ignore the crossed-out **$7.00 per GB** sitting next to every residential tier. No tier charges it, the discount badges run from "SAVE 50%" at 1 GB to "SAVE 80%" at 3,000 GB, and the $3.50 starting rate is the real list price. The $7.00 is an anchor, not a price anyone has paid recently.

## What the price cards leave out

**Add-ons.** Each account gets one free IP authorization, which lets you connect from your own address without a password. Unlimited authorizations cost a flat $5.00 a month. On 100 shared datacenter proxies, high concurrency adds $1.12 a month and the high priority network adds $0.75.

**Fair use.** Unlimited bandwidth plans guarantee at least 10 TB (10,000 GB). Past your threshold, speeds may drop as low as 10 Kbps, which is effectively a stop.

**Refunds.** The window is 48 hours from the original payment, and three conditions apply: usage under 1 GB on proxy server or static residential plans (under 0.1 GB on rotating residential), fewer than 1,000 proxies used, and a request to the support team. The terms say Webshare "may in its sole discretion" approve it, so this is not a 30-day money-back guarantee. There's no residential trial either; the free plan only tests datacenter connectivity.

**Renewal and cancellation.** Plans auto-renew by default. Cancelling means switching back to the free plan in the dashboard, which stops billing at the end of the term.

**Payment.** Visa, Mastercard, American Express, Discover, Diners, China UnionPay, JCB, Cartes Bancaires and Interac, plus Google Pay and Apple Pay. No PayPal, no crypto.

**Missing products.** There are no mobile proxies and no IPv6 proxies anywhere in the catalog. If your project needs either, this isn't the vendor.

👉 [Start on the free 10-proxy plan, no card required](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)

## IP quality: what a third-party test found

Proxyway's testing found Webshare's residential pool returning a 99.28% success rate at 0.86 seconds average response, which is competitive. The same testing found that only 22% of Webshare's US test IPs were classified as residential by IP2Location, and 0% of the UK ones. That's a sample, not a verdict on the whole pool, but it's the kind of number worth knowing if a target site checks IP classification rather than just blocking datacenter ranges.

Proxyway also notes that Oxylabs acquired Webshare in 2022 and likely supplies the residential IPs. Webshare's own pages contradict each other on static residential pool size, quoting both 100K+ and 60,000 IPs in different places.

## How Webshare's per-GB rate compares

Only rotating residential compares directly with other sellers. Figures below were compiled from third-party reviews in October 2026 and are per-GB residential rates.

| Provider | Residential price | Billing model |
| --- | --- | --- |
| DataImpulse | $1.00/GB | Pay as you go, traffic doesn't expire |
| Evomi (Core) | $0.49/GB | $49/month for 100 GB |
| Rayobyte (Premium) | $3.50/GB | Pay as you go at 1–49 GB, no monthly expiry |
| IPRoyal | $7.35/GB | Pay as you go, traffic doesn't expire |
| Webshare | $3.50 → $1.40/GB | Monthly subscription, fixed tiers |

Webshare's residential pricing is mid-to-high against pay-as-you-go sellers, and the subscription model is the real difference: you commit to a tier each month rather than holding a balance. If your traffic is spiky, that structure costs you money in unused gigabytes. If it's steady and large, the $1.40–$1.50 tiers are competitive.

The datacenter and static residential side is where Webshare is genuinely cheap. $2.99 for 100 proxies and $0.30 per static residential IP undercut most of the market.

## Which plan to buy

- **Only need to check that your code authenticates and connects** → free plan, 10 proxies, 1 GB. It tells you nothing about residential behaviour on your target.
- **Scraping public pages at low volume** → 100 shared datacenter proxies at $2.99. Move to 1,000 at $26.91 only when you actually need the concurrency.
- **Managing accounts that need a stable IP per profile** → shared static residential at $6.00 for 20. Buy exactly the number of profiles you have; the price doesn't improve below 500 anyway.
- **A target that blocks shared ranges** → private or dedicated datacenter, but test with the shared tier first. At $1.33 per proxy for dedicated, guessing is expensive.
- **Residential traffic under 10 GB a month** → Webshare's per-GB rate is hard to justify. Buy a pay-as-you-go block elsewhere and keep Webshare for the datacenter work.
- **Residential traffic above 100 GB, steady** → the 1,000 GB tier at $1.50/GB is where this product makes sense.

Two things to confirm before you enter card details: whether checkout charges the 30% or the ~33% yearly discount, and whether unused residential gigabytes carry over. Neither is answered on the pricing page.

👉 [Check today's Webshare pricing before you pick a tier](https://www.webshare.io/pricing?referral_code=ojw9i0sq22m8)
