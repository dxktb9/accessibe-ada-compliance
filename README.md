# Is accessiBe ADA compliant? What the FTC's $1 million order and a pending class action mean before you buy accessWidget (with plan pricing compared)

No, not on its own. accessiBe's own FAQ says AI alone cannot make a website accessible, and an FTC order finalized on April 21, 2025 bars the company from claiming its automated product can make any website WCAG compliant without evidence. Courts evaluate the underlying website too, so installing a widget is not what gets tested.

That doesn't make accessWidget useless. accessiBe is a web accessibility company whose flagship product, accessWidget, is an overlay that applies automated adjustments to a live site, sold alongside developer tools (accessFlow) and human services (accessServices). If you run a small site, got an ADA demand letter or worry about one, and have a budget of roughly $50 to $500 a month, the useful question is what the widget actually buys you, what it can't touch, and which plan fits. This page answers that with the current pricing and the legal record as of late 2026.

## Which plan most small sites should pick

> Most sites under 30,000 monthly visits land on **Micro ($59/month)** or **Growth ($179/month)**. The real fork between them is litigation support: Growth and above include a claims portal and a case manager if a demand letter arrives; Micro doesn't. If you've already received a letter, Growth is the safer pick. 👉 [Check accessWidget plans and current pricing](https://try.accessibe.com/nhnegj1mlx0q)

One honesty note before the table: these prices come from accessiBe's official pricing page and Shopify listing as checked on November 22, 2026. accessiBe's own FAQ still said plans "start at $49 a month" on an older page dated October 2025, so there is a published conflict. Treat the checkout page as the number that counts, and expect traffic-based pricing to change as your traffic changes.

| Plan | Monthly price | With annual billing (approx.) | Traffic cap | Key difference | Link |
| --- | --- | --- | --- | --- | --- |
| Micro | $59/mo | ~$41/mo | Up to 5,000 visits | Accessibility interface and automated adjustments; no litigation support | [Micro plan](https://try.accessibe.com/nhnegj1mlx0q) |
| Growth | $179/mo | ~$125/mo | Up to 30,000 visits | Adds litigation support: claims portal and case manager | [Growth plan](https://try.accessibe.com/nhnegj1mlx0q) |
| Scale | $479/mo | ~$335/mo | Up to 100,000 visits | Adds manual testing and custom fixes | [Scale plan](https://try.accessibe.com/nhnegj1mlx0q) |
| Enterprise | Quote only | Quote only | Custom | Custom terms for larger sites | [Request Enterprise pricing](https://try.accessibe.com/nhnegj1mlx0q) |

Annual billing runs roughly 30% off, per accessiBe's current pricing pages. The figures above are estimates from that discount, not guaranteed numbers; the checkout page shows the real math.

The Micro-versus-Growth tradeoff deserves one more sentence. Micro handles the automated adjustments at the lowest entry price, but if your reason for buying is fear of an ADA lawsuit, litigation support is the feature built for that scenario, and it starts at Growth. If you just want some accessibility improvements for visitors and have no legal concerns, Micro does that job.

## What the FTC order and the Parikh lawsuit actually changed

Both matters are settled facts of the record now, and together they define what you can and can't expect from this product.

The FTC case is final. The Commission announced a proposed order against accessiBe Inc. and accessiBe Ltd. on January 3, 2025, and made it final on April 21, 2025 with a 3-0 vote (File No. 222-3156). accessiBe paid $1 million, which the FTC can use for refunds to people who bought or subscribed to accessWidget, and the order bars the company from claiming, without evidence, that its automated products make any website WCAG compliant or keep it compliant. The complaint also alleged that accessWidget did not bring all customers' sites into compliance and that third-party articles and reviews were formatted to look independent without disclosing the connection. accessiBe did not admit or deny the allegations and has said it disagreed with the FTC's position.

Three takeaways for a buyer, in plain terms:

1. **Overlays are not banned.** The FTC penalized the vendor for marketing claims, not the tool itself, and it did not fine businesses for buying the widget.
2. **Legal responsibility for your site stays with you.** The order does not shift ADA exposure from the site owner to the tool vendor.
3. **The widget is not a defense.** One practitioner who reviewed 41 demand letters and complaints received between January 2024 and August 2026 found overlays installed on 23 of those sites, and zero of the 41 letters cited a failure a widget could plausibly fix. The cited failures were the kind a widget can't repair: a checkout a keyboard can't finish, a form with no accessible name, a button with no label. Courts don't reduce damages because a widget was installed.

The other case is the one buyers should read more closely. In June 2024, a New York dermatology practice, joined by two other businesses, sued accessiBe in the Southern District of New York (*Parikh v. accessiBe*, No. 1:24-cv-04848). The complaint alleges accessiBe promised WCAG and ADA compliance, protection from lawsuits, and legal support, and that all three plaintiffs were sued under the ADA anyway. It also cites a survey of ten federal district courts in which at least 91 lawsuits targeted websites running accessiBe products. These are allegations, accessiBe disputes them, and nothing has been proven.

On March 31, 2026, Judge P. Kevin Castel dismissed most claims, including the New York deceptive-practices claim, but kept one alive: breach of contract, limited to the claim that accessiBe misrepresented the widget's ability to ensure WCAG and ADA compliance. The court found the plaintiffs bound by the terms of service but ruled the terms' liability limitation unenforceable as applied to that claim. accessiBe filed its answer on June 25, 2026. As of November 2026 there is no class certification, no settlement, no fund, no administrator, and no claim form. Anything online promising accessiBe settlement payouts has no court document behind it.

Quick answers to the three questions buyers ask most:

**Will I still get sued if I use accessiBe?** Yes, it remains possible. accessiBe's current FAQ says so directly: no accessibility tool can eliminate legal risk, and what the company claims to offer is risk mitigation, monitoring, and documentation of your efforts.

**Did the FTC ban overlays?** No. The order restricted marketing claims by this one vendor. Nothing stops you from buying or installing an overlay.

**Is there settlement money to claim?** No. The Parikh case is live and unsettled, and as of November 14, 2026, the FTC's refund page does not list an accessiBe refund program, even though the $1 million payment is technically available for that purpose.

If the litigation-support tier is what interests you, that's where the plan choice matters. 👉 [See accessWidget plans that include litigation support](https://try.accessibe.com/nhnegj1mlx0q)

For balance: there is one case accessiBe cites where an overlay helped. In *Erkan v. David A. Hidalgo*, a federal district court in New York dismissed an ADA suit and mentioned the site's accessibility widget among improvements sufficient to convince the court problems wouldn't recur. That's a real decision and a narrow one. The widget was one improvement among several, on one site, in one case, and it doesn't outweigh the FTC's finding that the compliance claim itself was false or unsupported.

## What accessWidget can do, and what it never touches

Setup is genuinely simple: one line of JavaScript, installable through Google Tag Manager or CMS plugins for WordPress, Shopify, Wix, Squarespace, Joomla, Magento, and other platforms. accessiBe says the script loads asynchronously and doesn't slow your site. It works on the live site and targets WCAG 2.1 AA success criteria.

The screen-reader handling is opt-in. Visitors turn on screen-reader mode themselves with Alt + 1 on Windows or Option + 1 on Mac, and accessWidget is designed not to detect screen readers or identify visitors using assistive technology. accessiBe states its data practices meet GDPR and CCPA requirements.

Here's where the limits sit, and they matter more than the feature list:

- The overlay doesn't change your source code. If you cancel the subscription, the fixes disappear.
- Third-party domains, subdomains, PDFs, and embedded media are outside the default scope. accessiBe publishes an "Excluded Issues" page listing these, and covering them requires separate services.
- Some barriers need human judgment, as accessiBe's own FAQ concedes: whether alt text meaningfully describes an image, or whether a checkout flow actually works with only a keyboard.
- Source-code-level remediation is a different product, accessFlow, which is quote-based and aimed at developer teams. accessScan is a free single-page check if you want a quick look at common issues. accessServices adds manual audits, VPATs, and testing by users with disabilities, all quoted per project.

The Overlay Fact Sheet, an open letter signed by more than 1,000 people, argues overlays cannot make a site compliant and may interfere with the assistive technology disabled visitors already use. Whether or not you accept that in full, it explains why the practical framing is "one layer in a broader program" rather than a standalone fix. 👉 [Start accessWidget at $59/month](https://try.accessibe.com/nhnegj1mlx0q)

## What a year of accessWidget actually costs

Using the roughly 30% annual discount as published on the pricing pages, the estimated math looks like this:

- **Micro:** $59 × 12 = $708 billed monthly, versus about $41/month on annual billing, roughly $495/year. Annual saves around $210.
- **Growth:** $179 × 12 = $2,148 monthly, versus about $125/month annual, roughly $1,505/year. Annual saves around $640.
- **Scale:** $479 × 12 = $5,748 monthly, versus about $335/month annual, roughly $4,025/year. Annual saves around $1,720.

These are approximations derived from the stated discount, and the checkout page is the final word. On top of that, accessiBe's own pages point to the federal accessibility tax credit, which can reach up to $5,000 for businesses making accessibility efforts; whether you qualify is a question for your accountant, not for a pricing page. 👉 [Compare monthly and annual accessWidget pricing](https://try.accessibe.com/nhnegj1mlx0q)

## How accessiBe compares on price

If you're shopping the category rather than set on one vendor, AudioEye's entry-level automated plan is listed around $49/month in Capterra and G2 directories (a directory listing, so treat it as an estimate), with higher tiers quoted per project and built around expert-guided or expert-done remediation. No FTC action comparable to accessiBe's April 2025 order has been reported for AudioEye as of November 2026. The structural difference is that accessiBe publishes its automated tiers transparently ($59 to $479/month) and pushes source-code work to a separate quote-based product, while AudioEye's automated entry is cheaper and its expert work is bundled higher up. Neither approach makes a site compliant on its own.

## A note if you run a government website

If "April 2026 ADA compliance deadline" is why you're here, that date is no longer current. The Department of Justice published an interim final rule on April 20, 2026 for ADA Title II, moving the compliance deadline for state and local governments serving 50,000 or more people from April 24, 2026 to April 26, 2027, and for smaller governments and all special district governments from April 26, 2027 to April 26, 2028. The later deadlines give more runway, but they don't change the underlying standard, and an overlay alone still won't get a government site there.

## The deciding rules

Match the plan to your situation:

- Up to 5,000 monthly visits, no demand letter, want baseline accessibility improvements → Micro at $59/month.
- Worried about lawsuits, or already holding a demand letter → Growth at $179/month, for the claims portal and case manager.
- Up to 100,000 visits and want manual testing and custom fixes included → Scale at $479/month.
- Need PDFs, subdomains, or VPATs remediated, or want source-code fixes → the overlay doesn't cover those; ask about accessFlow or accessServices before assuming any plan does.

Two things to confirm before you pay. First, the current price on the checkout page, since accessiBe's own older FAQ said $49 while the November 2026 listings show $59. Second, the traffic measurement: caps are judged using Similarweb data for your domain, which can disagree with your own analytics, so a site you think is small might land in a higher tier. 👉 [Pick the accessWidget plan that fits your traffic](https://try.accessibe.com/nhnegj1mlx0q)
