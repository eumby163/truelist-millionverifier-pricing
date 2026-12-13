# Truelist vs MillionVerifier: Which Is Cheaper for 10K, 250K or 1M Emails? (Catch-All Billing, Credit Packs and the 250K Gap)

Truelist is cheaper for lists up to 250,000 addresses. MillionVerifier takes over from 500,000 upward, where $299 for 500,000 checks and $449 for a million undercut Truelist's $350 and $700. In between sits an awkward case most comparisons skip: MillionVerifier sells no 250,000 package, so cleaning 250,000 addresses there means buying the 500,000 pack for $299, while Truelist charges $225 for exactly 250,000.

A second variable moves the real bill more than the table does. Truelist charges 3 credits for every catch-all address it resolves; MillionVerifier refunds the credits spent on catch-all and risky rows and returns a flag instead of a verdict. What follows is the per-tier price list, the catch-all arithmetic on a worked example, and one subscription detail that catches people buying Truelist Unlimited for a list that never reaches a million.

> **Quick pick**
> - **List under 250,000 addresses:** buy the matching Truelist credit pack, from $14 for 10,000. Credits never expire, so an unused balance carries to the next campaign.
> - **One large clean of 500,000 or more:** MillionVerifier's $299 and $449 packs are the lower number at that size.
> - **B2B list heavy with catch-all domains that you want resolved into valid or invalid:** Truelist, and budget 3 credits per resolved catch-all rather than 1.
>
> 👉 [See Truelist's current credit packs and per-1,000 rates](https://truelist.io/pricing?via=li-wen)

## Truelist plans in full

Truelist sells credits in one-off packs, plus a monthly Unlimited plan for senders who validate continuously. Both routes exist side by side; you are not forced into a subscription to buy credits.

| Plan | What you get | Price | Billing | Buy |
| --- | --- | --- | --- | --- |
| Free | 100 validations, no credit card | $0 | One-off | [Start with the free allowance](https://truelist.io/pricing?via=li-wen) |
| Pay-as-you-go credits | 1 credit per standard check, credits never expire, volume rate applies to the whole purchase | $1.40 per 1,000 at 1,000 credits down to $0.70 per 1,000 at 1,000,000 | One-off, no expiry | [Buy a credit pack](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 12-month term | Unlimited standard validation, 10,000 enhanced catch-all resolutions per month, deliverability monitoring for 25 domains and 50 sending IPs, API access, unlimited team members | $799/mo | 12 months, billed upfront (about $9,588) | [Compare Unlimited with buying credits](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 6-month term | Same inclusions as the 12-month plan | $899/mo | 6 months | [See the 6-month terms](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 3-month term | Same inclusions as the 12-month plan | $999/mo | 3 months | [See the 3-month terms](https://truelist.io/pricing?via=li-wen) |
| Deliverability monitoring | Standalone monitoring add-on | $49/mo | Monthly | [Add monitoring](https://truelist.io/pricing?via=li-wen) |
| Enterprise | Custom terms, SLA, SSO | From $2,000/mo | Custom contract | [Ask about Enterprise](https://truelist.io/pricing?via=li-wen) |

Credit packs at the sizes most people buy: 10,000 for $14, 25,000 for $27.50, 50,000 for $55, 100,000 for $90, 250,000 for $225, 500,000 for $350, 1,000,000 for $700. The smallest purchase is 1,000 credits at $1.40. Past a million, Truelist quotes per project rather than publishing a rate.

## Price by list size, side by side

Same number of checks, one pass, published rates. All figures are list prices read from each vendor's own site between 2 November and 5 December 2026, before any limited-time promotion.

| List size | Truelist | MillionVerifier | Cheaper |
| --- | --- | --- | --- |
| 10,000 | $14 | $39 | Truelist |
| 50,000 | $55 | $89 | Truelist |
| 100,000 | $90 | $149 | Truelist |
| 250,000 | $225 | No 250,000 pack; nearest is 500,000 for $299 | Truelist |
| 500,000 | $350 | $299 | MillionVerifier |
| 1,000,000 | $700 | $449 | MillionVerifier |

Two structural differences explain the shape of that table. Truelist prices by bracket and applies the bracket rate to the entire purchase, so $0.90 per 1,000 holds all the way from 100,000 to 250,000. MillionVerifier skips the 250,000 pack entirely; the gap between its 100,000 and 500,000 packages means anyone with a quarter-million addresses pays $299 for capacity they will not use.

Both vendors give new accounts 100 free checks without a card, and neither expires unused credits. MillionVerifier's entry pack is 10,000 credits for $39; Truelist lets you start at 1,000 for $1.40, which matters if you want to trial the output quality on a slice of your own list before committing.

## How catch-all addresses are billed, and why it flips the math

Truelist charges 1 credit for a standard check. When that check returns "unknown", which is the usual result on accept-all domains, Enhanced Validation can run: each address it resolves costs 3 credits. On a list with a normal catch-all share, the effective price per row is above the 1-credit figure in the tables. On a mostly catch-all list, it can be two to three times higher.

MillionVerifier goes the opposite way. Its help documentation says credits consumed by risky, unknown and catch-all results are added back to your balance when a job finishes, as credits rather than cash, and its homepage describes catch-all verification as included at no extra cost. You spend less on those rows, and what you receive is a "risky" label rather than a resolved valid-or-invalid answer.

A worked example, with the assumptions stated: 100,000 addresses, 30% sitting on catch-all domains, every one of those returning "unknown" and every one resolved by the enhanced check.

- **Truelist:** 70,000 standard checks at 1 credit plus 30,000 enhanced at 3 credits equals 160,000 credits. Two 100,000-credit packs ($180) cover it; so does a single 250,000 pack ($225). The 100,000-credit table price is $90, so the real bill is roughly double.
- **MillionVerifier:** the 100,000 pack costs $149 up front, the catch-all and risky rows come back as credits, and you end the job with a flag on 30,000 addresses rather than a verdict.
- **If catch-all is only 5%:** 95,000 plus 15,000 comes to 110,000 credits, which is one 100,000 pack plus a top-up. At low catch-all density the headline price is close to the truth.

Change the assumption and the numbers move, but the direction does not. If your B2B list runs 25% or more catch-all, price Truelist at roughly 1.5 to 3 credits per row before comparing it with anything. 👉 [Check Truelist's credit pricing against your catch-all share](https://truelist.io/pricing?via=li-wen)

## Subscription vs credit packs: the crossover is higher than it looks

$799 a month sounds like the volume deal until you put it next to the pack price. A 1,000,000-credit pack costs $700, which is less than one month of Unlimited, and Truelist's lowest published rate of $0.70 per 1,000 works out to about 1.14 million addresses before $799 a month is the cheaper route at list prices. Above a million, pricing moves to a quote, so the exact crossover depends on what Truelist offers for your volume.

The 12-month plan is billed upfront at roughly $9,588, so the commitment is real money rather than a monthly cancel-anytime fee. Shorter terms cost more per month: $899 on six months, $999 on three.

Unlimited does bundle things the pack does not. It includes 10,000 enhanced catch-all resolutions a month, monitoring for 25 domains and 50 sending IPs, API access and unlimited seats. Deliverability monitoring alone is $49 a month, so a team that would buy that separately and burn through thousands of catch-all resolutions every month closes part of the gap. A team validating 200,000 addresses once a quarter should not be on it.

MillionVerifier publishes no subscription at all. Every clean is a fresh purchase: re-checking the same 100,000-address list monthly costs $149 each time. 👉 [Compare Truelist Unlimited with the one-off pack you actually need](https://truelist.io/pricing?via=li-wen)

## Which one fits your list

**By size.** Up to 250,000 addresses, Truelist wins at every tier, including the 250,000 case where MillionVerifier has no matching pack. At 500,000 and above, MillionVerifier's $299 and $449 are the lower published prices and the gap widens with volume; its packages run up to 50 million credits, where the rate falls to roughly $0.17 per 1,000.

**By catch-all density.** If a large share of your list is accept-all domains and you need a valid-or-invalid answer to decide whether to send, Truelist's 3-credit enhanced check is the feature you are paying for. If a "risky" flag is enough and you would rather not pay extra for those rows, MillionVerifier's refund behaviour suits you better.

**By cadence.** Both vendors charge per pass, so a list you re-clean monthly means repurchasing monthly. Only Truelist offers a flat plan, and it needs volume above roughly 1.14 million a month at published rates to beat buying packs.

**By contract preference.** MillionVerifier has no subscription and no commitment. Truelist's credit packs are equally commitment-free; only Unlimited carries a 3, 6 or 12-month term.

Where MillionVerifier is the better buy: a single large clean of half a million addresses or more, a list you would rather see flagged than resolved, and any situation where you refuse to prepay a year of service. It also refunds your last payment if your hard bounce rate comes in above 4% after verifying, a term Truelist's published pricing does not match.

## FAQ

**Do credits expire with either vendor?** No. Both state that purchased credits never expire.

**How many free checks do I get?** 100 with each, no credit card required. Enough to run a sample of your own list through both and compare the verdicts on the addresses you care about.

**Does MillionVerifier have a subscription?** No. Credit packs only, from 10,000 credits for $39 up to 50 million.

**I have exactly 250,000 addresses. What do I buy?** Truelist's 250,000 pack at $225. On MillionVerifier the nearest options are 100,000 for $149 or 500,000 for $299, and 100,000 will not cover the list.

**Does Truelist have a refund policy like MillionVerifier's 4% hard bounce guarantee?** Nothing equivalent appears on its published pricing. Treat the free 100 checks as your quality check before buying a large pack.

**Is a million-address clean cheaper on the monthly plan?** No. At $700, the 1,000,000-credit pack costs less than one month of Unlimited at $799.

## Before you buy

Two numbers decide this purchase: the size of the list in front of you now, and the share of it sitting on catch-all domains. Size picks the vendor, since the crossover is 250,000 on one side and 500,000 on the other. Catch-all share picks the real price, because Truelist bills 3 credits for each address it resolves while the table assumes 1.

If your list is a quarter-million rows or fewer, or your list is B2B and you want the catch-all rows turned into answers, the Truelist pack is the straightforward buy, and unused credits keep until the next campaign. 👉 [Start with 100 free validations, then buy the pack that matches your list](https://truelist.io/?via=li-wen)
