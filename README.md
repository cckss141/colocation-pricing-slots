# CentrixNodes Colocation Pricing: What Do 1U to 4U Slots Cost, What Does $60 a Month Cover, and When Do You Need a Quote?

A 1U colocation slot at CentrixNodes in Buffalo, New York runs **$60.00 a month**. The 2U is $110.00, the 3U is $150.00, and the 4U is $200.00, and every one of those figures includes 1 Amp of power and 40TB of bandwidth on a 1–10Gbps uplink. Quarter cabinets, half cabinets and full racks are priced on request, with no public number anywhere on the site.

The gap between the sticker price and your actual invoice is the part worth reading about. Extra power, extra IPv4 addresses, more bandwidth and mounting rails are all listed as add-ons without published unit prices, and one support add-on on the 1U configurator turns into a recurring $5/month after the first month. Below is the full table, the per-U math that decides which slot to book, what has to happen before your box goes live, and the cases where renting a dedicated server from the same provider is the cheaper call.

> **Quick pick:** one chassis, 1U or 2U tall. If it fits in 1U, take the **$60/mo 1U** and put the savings toward power headroom. If you're weighing 3U against 4U, note that both sit at **$50 per U**, so the fourth U costs $50 and nothing more per unit.
> 👉 [Check the current 1U colocation configuration](https://billing.centrixnodes.net/aff.php?aff=153)

## CentrixNodes colocation plans and prices

All four plans below are monthly, in USD, and shown as "From" prices on the official colocation page. No annual or multi-year term appears anywhere on the pricing page or the configurator.

| Plan | Power and bandwidth included | Monthly price | Per rack unit | Order |
| --- | --- | --- | --- | --- |
| 1U | 1 Amp, 40TB | $60.00 | $60.00/U | [1U colocation slot](https://billing.centrixnodes.net/aff.php?aff=153) |
| 2U | 1 Amp, 40TB | $110.00 | $55.00/U | [2U colocation slot](https://billing.centrixnodes.net/aff.php?aff=153) |
| 3U | 1 Amp, 40TB | $150.00 | $50.00/U | [3U colocation slot](https://billing.centrixnodes.net/aff.php?aff=153) |
| 4U | 1 Amp, 40TB | $200.00 | $50.00/U | [4U colocation slot](https://billing.centrixnodes.net/aff.php?aff=153) |
| Quarter cab, half cab, full rack | Not published | Priced on request | — | [Ask for a cabinet quote](https://billing.centrixnodes.net/aff.php?aff=153) |

Every tier includes the same feature set: a server management panel, a firewall panel, DDoS mitigation, and 24/7 access to the suite. The 3U is tagged "Best rate" on the site, which is accurate as far as it goes, though the 4U carries the identical $50 per-U figure.

One wording issue you'll run into if you read the brand's promotional threads before the price page: those posts describe colocation as including "unmetered bandwidth." The colocation pricing page itself lists **40TB** per plan. The pricing page is the more specific and more current source, so plan around 40TB, and treat the "unmetered" phrasing as a promo-thread leftover.

## What the $60 base price does not cover

The configurator for the 1U slot exposes the real variables. Alongside rack space you're asked to set power, IPv4 address count, monthly bandwidth, operating system, DDoS protection level, rails and uplink speed. Several of those are priced "additional available" rather than included.

**Power** starts at 1 Amp. Anything above that is an add-on, and the site doesn't publish a per-amp rate, so the number only appears when you build the order.

**IPv4** addresses are additional. Again, no unit price is published on the colocation pages, so if you need a block rather than a single address, price it before you commit.

**Bandwidth** beyond 40TB is an add-on. The overage policy for exceeding the included allowance isn't documented publicly either, which is a question for a ticket rather than a guess.

**Rails** are a configurable line item. If your chassis didn't ship with rack ears or a rail kit, this is a real cost.

Then there's **Centrix Flow Support**, the branded premium support tier with a dedicated support channel. The configurator lists it as free for the first month, then **$5/month recurring**. It's easy to accept at checkout and forget about. If you don't want it after month one, cancel it, or it keeps billing.

Working the other direction, the same configurator lists **free server migration** from another provider, marked FREE. For colocation the hardware is already yours, so what's on offer is help getting an existing setup moved over rather than a hardware build.

## Picking a slot: the marginal cost of each extra U

The step costs are more useful than the per-U averages when you're deciding.

Going from 1U to 2U adds **$50/month** and drops your per-U rate from $60 to $55. Going from 2U to 3U adds **$40/month**, the smallest jump on the ladder, and takes you to $50/U. Going from 3U to 4U adds **$50/month** and leaves the per-U rate unchanged at $50.

The practical reading: 3U is where the per-U rate bottoms out, but 4U doesn't punish you for taking more space. If you're already at 3U because of a deep chassis plus a switch, the fourth U costs the same $50 as the first upgrade step did. A PDU, a KVM, or a second chassis that fits in 1U all become cheap additions at that point. If you genuinely only have a 1U box, the 2U at $110 buys you one extra U and nothing else; the power allowance stays at 1 Amp, so you're paying $50/month for air around your server.

Above 4U the public pricing stops. Quarter, half and full cabinets go through a ticket, and the site says explicitly that they're priced on request. Anyone planning a multi-machine deployment should open that conversation before assuming the per-U rates scale linearly.

👉 [Price out a 2U slot with your power and IP requirements](https://billing.centrixnodes.net/aff.php?aff=153)

## How long until your server is racked

Colocation is in the manual-setup bucket. CentrixNodes states that most services provision automatically once payment clears, typically within minutes, but names dedicated servers, colocation, custom configurations and unusually large orders as products that need manual setup, hardware allocation or secondary fraud verification. The site says you'll be notified at checkout or by email if your order falls into that group.

In practice that means you shouldn't book a colocation slot expecting the same few-minute turnaround as a game server or VPS. The racking and handover happen at the Buffalo facility once the order lands, and the timing is confirmed per order. Don't schedule a migration window off an assumed same-day turnaround.

What to have ready before you order:

1. **Power draw.** 1 Amp is included. Know what your chassis actually pulls at load, because the upgrade price isn't published and you don't want to discover it mid-build.
2. **Uplink speed.** The facility supports 1–10Gbps. Pick the port speed you need rather than defaulting to the top option.
3. **IPv4 count.** Decide whether one address is enough before checkout, since extra addresses are a paid add-on.
4. **Operating system and rails.** Both are configurator fields. If you're shipping a chassis with no rail kit, sort that out up front.
5. **Bandwidth estimate.** 40TB covers a lot of game server traffic; a busy file or media host can burn through it faster than expected.

## The network and DDoS side

Colocation customers sit behind the same network as everything else in the building. That's a 1–10Gbps uplink with what the company describes as "On-Premise + GSL 24Tbit/s+" capacity: local mitigation in Buffalo combined with upstream filtering through Global Secure Layer, which scrubs malicious traffic before it reaches hosted services.

The listed coverage includes volumetric floods, reflection and amplification attacks, resource-exhaustion attacks and game-specific traffic attacks. For a game server that has been knocked offline before, upstream scrubbing is the part that matters, since it keeps attack traffic off the port your players are connecting to.

Two honest caveats. The 24+ Tbit/s figure is combined mitigation capacity across the provider's infrastructure, not a per-customer allowance; your actual port is 1–10Gbps. And "DDoS protection included" is not the same as a written SLA with credits attached, which the public pages don't provide.

## Who should not colocate here

If you don't already own the hardware, colocation is the wrong shape of purchase. You'd be paying $60/month for space, power and a network connection, then still buying a server, shipping it, and paying for any extra power or IPs on top.

CentrixNodes sells the alternatives directly. Its budget VPS plans start at **$4.25/month** per the brand's own promotional post, and dedicated servers start at **$80/month** with root access and 10Gbps networking. For a single Minecraft or FiveM instance, or a small site, those are less money and no shipping. One caveat on dedicated: at the time of writing, a large share of the Ryzen listings on the billing store show out of stock, with availability concentrated in a handful of dual-Xeon E5 v4 configurations, so check stock before you plan around a specific CPU.

The other group that shouldn't start here is anyone who needs a cabinet. Below 4U the pricing is public and simple. At quarter-cabinet and above you're in quote territory, and you'll get further with a ticket listing your U count, power draw and bandwidth estimate than with a price comparison.

👉 [Compare dedicated server configurations and stock](https://billing.centrixnodes.net/aff.php?aff=153)

## FAQ

**Does the WELCOME 25% off code apply to colocation?**
Unconfirmed. The code appears in the brand's official promotional post as 25% off a first month, and the colocation price page shows no discounted or struck-through pricing. Whether it applies to colocation specifically, whether there's a minimum spend, and whether it stacks with anything else aren't stated. Ask through a ticket before you assume the discount.

**Is there annual billing?**
Only monthly pricing is displayed, on both the colocation page and the configurator. No annual rate or annual discount is published.

**Do you get 24/7 access to the facility?**
Yes. 24/7 access to the suite is listed as included on all four plans, alongside the management panel and firewall panel.

**What happens if you go over 40TB?**
Not published. The bandwidth line is listed as an add-on, but the overage rate and the policy for exceeding the allowance aren't documented on the public pages.

**How is CentrixNodes rated?**
The brand's own promotional post cites a 4.5 out of 5 Trustpilot score across 100+ reviews and links to its Trustpilot page. That's the company's claim, not an independently verified figure, so read the reviews yourself if social proof matters to your decision.

## The final rule

One 1U chassis: take the **$60/month 1U**. One chassis that needs 3U of clearance: take the **$150/month 3U**, and if a switch, PDU or spare chassis would fit, the **$200/month 4U** adds a U for $50 without changing the per-U rate. Quarter cabinet or larger: open a ticket, because there is no public number to compare against.

Before you order, confirm two things with the provider: that 1 Amp and 40TB leave enough headroom for your actual load, and whether you need additional IPv4 addresses beyond the default. Those two line items are the most likely reason your invoice lands above the advertised starting price.

👉 [Start a CentrixNodes colocation order in Buffalo, NY](https://billing.centrixnodes.net/aff.php?aff=153)
