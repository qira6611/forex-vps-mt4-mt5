# MilesWeb Forex VPS: What Does It Cost, Will It Run Your MT4/MT5 EAs, and Can You Get a Refund? (Prices From $19.80/mo, 32 Locations, and Four Numbers the Site Can't Agree On)

MilesWeb's Forex VPS starts at $19.80/mo on one page and $25.49/mo on two others, both on the same global site, with no explanation of the gap. The product itself is consistent across every page: a Windows VPS with dedicated CPU, RAM and bandwidth, NVMe SSD storage, a 1 Gbps connection, full RDP access, 32 data-centre locations, and support for MT4, MT5, cTrader, TradingView and Expert Advisors running around the clock. What is not consistent: the entry price, the uptime figure, the refund window, and the Windows version. This is the pre-checkout checklist for those four numbers, plus how to pick a location and which configuration is worth paying for, and, just as usefully, who should not buy this at all.

> **Quick version:** if you run one MT4 or MT5 terminal with a single EA on one or two charts, the cheapest tier MilesWeb shows at checkout is the sensible starting point, but check the RAM figure on the order page first because the marketing pages publish no specs. More than a couple of EAs, several terminals, or any backtesting pushes you up a tier. All plans include dedicated resources, NVMe, 1 Gbps and RDP.
> 👉 [See MilesWeb Forex VPS plans and current checkout prices](https://my.milesweb.com/aff.php?aff=8575)

## What MilesWeb publishes, page by page

MilesWeb runs separate sites for different regions, and the Forex VPS page on each one quotes its own terms. Here is what each page actually says, so you know which set of numbers you are agreeing to.

| Page | Starting price | Uptime claim | Money-back | Locations |
| --- | --- | --- | --- | --- |
| Global site, "Forex VPS Hosting" | $19.80/mo | 99.95% | 7 days | 32 |
| Global site, "Cheap Forex VPS Hosting" | $25.49/mo | 99.9% | 30 days | 32 |
| UK site | No price shown on the page | 99.95% | Not stated on the page | 32 |
| India site | ₹899/mo | 99.9% | 30 days | 32 |
| UAE site | $25.49/mo | 99.9% | 30 days | 32 |

Two things stand out in that table. The first is that the same global domain carries two Forex VPS pages with different prices, and nothing in the captured text says whether these are different tiers, different promotions, or one page lagging behind the other. The second is that the UK page pushes you to a plans button without quoting a number at all, so you will not know the UK price until you are in the cart.

## Where the plan names and the specs should be, there is a blank

None of these pages name a single plan. There is no Starter, no Pro, no published CPU, RAM or disk allocation, no billing-cycle table, no renewal price, and no original-versus-discounted comparison. Every page promises "guaranteed resources like CPU, RAM and bandwidth fully dedicated to your Forex VPS server, no sharing" and enterprise-class NVMe, but the actual numbers live behind the plans button.

That is not a reason to walk away. It is a reason to open the checkout page with a specific question in mind and read what you are buying before you pay. The pages are marketing copy; the order form is the contract.

Two practical checks once you are there:

- **Write down the RAM and CPU of the tier you are choosing**, not just the price. Forex traders outgrow an entry VPS through RAM, rarely through disk.
- **Note the billing period the quoted price applies to.** The advertised monthly figures do not state whether they assume a longer prepaid term. If the cart total does not match the advertised monthly rate, that is your answer.

## How much machine MT4, MT5 and an EA actually need

The confirmed feature set matters more than the jargon: dedicated CPU, RAM and bandwidth with no overselling, enterprise NVMe storage, a 1 Gbps network port, full administrator access so you can install whatever you like, and complete RDP access from a Windows PC, a Mac, or an Android phone or tablet. MT4, MT5, cTrader and TradingView are all supported, and Expert Advisors can run continuously.

The practical translation:

- **One terminal, one EA, one or two charts.** Entry tier. An EA on a single pair with a standard moving-average or breakout logic is not resource-hungry. The bigger constraint is RAM once you attach custom indicators.
- **Several EAs, or several terminals across brokers.** Step up on RAM first. Multiple terminals multiply memory use, and a VPS that swaps will miss ticks regardless of how good the network is.
- **Backtesting or optimisation runs.** These are CPU-bound and spike for hours. If you plan to run them on the live box, buy headroom; if you plan to run them occasionally, do them on your own machine and keep the VPS for execution.
- **Multiple trading accounts.** MilesWeb says the VPS can manage several accounts, but the exact number "depends on factors like your chosen plan's resources, your individual trading style, and the software you use." No page gives a figure, so treat any specific number you read elsewhere as invented.

One claim worth verifying yourself: "no overselling." After setup, open Task Manager on the VPS and watch CPU and memory under your normal EA load. If the box behaves like it has the resources you paid for, the claim holds for your purposes. That takes five minutes and settles a marketing argument with data.

## Picking a location: distance to your broker, not distance to you

The 32 locations are real and specific. The European set includes London, Manchester, Frankfurt, Amsterdam, Madrid, Paris, Stockholm and Warsaw. Asia covers Tokyo, Osaka, Seoul, Singapore, Mumbai, Bangalore and Delhi NCR. Elsewhere: New York Area, Chicago, Dallas, Atlanta, Miami, Seattle, Los Angeles, San Francisco Bay Area, Toronto, São Paulo, Santiago, Mexico City, Johannesburg, Tel Aviv-Yafo, Sydney, Melbourne, Honolulu.

The rule MilesWeb itself gives is the right one: launch the VPS closest to your broker's servers, not closest to your desk. Latency that matters is the round trip between your VPS and the broker's execution engine.

- **Broker servers in London or elsewhere in the UK:** London or Manchester.
- **Broker servers in Frankfurt or the Cyprus region:** Frankfurt or Amsterdam. Both sit close enough to the main European liquidity hubs to keep round trips short.
- **Asia-based brokers or Asian sessions:** Tokyo, Osaka, Seoul, Singapore, Mumbai.
- **Middle East and Israel:** Tel Aviv-Yafo. Note that the location list contains no Dubai, so a UAE-based trader is not getting an in-country server despite the UAE site's framing.
- **US brokers:** New York Area or Chicago, depending on where the broker's matching engine sits.

One inconsistency to be aware of: one global page lists "New Jersey" and "Silicon Valley", while the others list "New York Area" and "San Francisco Bay Area". These are almost certainly the same facilities under different labels, but confirm the exact city on the order form if your strategy is sensitive to a few milliseconds.

## The four numbers the site can't agree on

These are the items to resolve before you pay, because each one changes what you are buying.

**1. The entry price.** $19.80/mo and $25.49/mo both appear on the global site, and $25.49 also appears on the UAE site, while the India site quotes ₹899/mo. Do not assume $19.80 is a discounted version of $25.49; nothing on the pages supports that reading. Treat the cart total as the only real price.

**2. Uptime.** The "Forex VPS Hosting" page and the UK page say 99.95%. The "Cheap Forex VPS Hosting" page, the India site and the UAE site say 99.9%. Over a 30-day month that is roughly 22 minutes versus 43 minutes of allowed downtime, and the pages use "SLA", "guarantee" and "promise" interchangeably. Ask what happens if the target is missed, because a number without a remedy is marketing.

**3. The refund window.** Two pages promise 7 days; three promise 30 days. The 7-day wording sits on the same page that quotes $19.80. MilesWeb's Trustpilot company profile lists a 30-day money-back guarantee, which is consistent with the majority of pages but does not bind the product you buy. Read the refund clause on the checkout page and screenshot it. If you are testing whether an EA behaves the same on a server as it does at home, the difference between 7 and 30 days is the difference between a real trial and a rushed one.

👉 [Check the current price and refund terms on the MilesWeb order page](https://my.milesweb.com/aff.php?aff=8575)

**4. The Windows version.** The FAQ on the "Cheap Forex VPS Hosting" page answers the operating-system question with "we offer the Windows 2016 operating system". The MT5 paragraph on that same page says MT5 comes pre-installed on "Windows 2026 OS", and the same phrase appears on two other pages. There is no Windows Server release by that name, so treat it as a template placeholder rather than a fact. If your EA depends on a specific .NET build, open a support ticket before ordering and ask which Windows Server version is actually provisioned. The UK page adds that configuration is done by the team within a few minutes of payment, so you can ask and get an answer before you commit.

## Who should not buy this

A Forex VPS solves one problem: keeping a trading terminal and its automation running when your own machine, power or connection is not. If you place trades manually during sessions you are awake for, hold positions for minutes at a time, and have a stable fibre connection, you are paying monthly for redundancy you will not use. A VPS also does nothing for spreads, slippage or broker execution quality. Traders who blame latency for results they get from a home connection with 30 ms to the broker usually have a strategy problem, not a hosting problem.

The clear cases for buying: EAs that must trade outside your waking hours, strategies that react to news releases at 3 a.m., multiple accounts that need to run simultaneously, and any setup where a home power cut would leave a position unmanaged.

## Setup, upgrades, and what happens after payment

There is no setup fee on any of the pages. Once payment is confirmed, the server is provisioned immediately, and the UK page describes the team completing configuration within a few minutes. Upgrades are handled without downtime, without data loss, and with the IP address preserved, which matters if your EA or broker whitelist is tied to a fixed IP. All plans include 24/7 support.

Trustpilot shows a 4.8 score from 541 reviews as of December 2026 for MilesWeb as a hosting company overall. That rating covers shared hosting and support tickets as much as VPS, so read it as a signal about the company, not about this specific product line. The pages themselves carry one anonymous support testimonial, which is worth about what you would expect from a quote chosen by the vendor.

## The decision, in one place

- **One MT4 or MT5 terminal, one EA, one or two pairs:** the lowest tier, with RAM confirmed at checkout.
- **Multiple EAs or terminals:** one or two tiers up, RAM first.
- **Backtesting on the live box:** buy CPU headroom or run optimisations elsewhere.
- **Broker in London:** London or Manchester. **Frankfurt or Cyprus:** Frankfurt or Amsterdam. **Asia:** Tokyo, Osaka, Seoul, Singapore or Mumbai. **Middle East:** Tel Aviv-Yafo.
- **Testing an EA's live behaviour:** you want the 30-day refund window, so buy on a page that states it and confirm it on the invoice.

Before you pay, do two things: read the refund clause on the checkout page and keep a copy, and send a ticket asking which Windows Server version your VPS will run. Those two answers, not the landing-page copy, determine whether the box you rent matches the one you planned for.

👉 [Start with MilesWeb Forex VPS and choose your location](https://my.milesweb.com/aff.php?aff=8575)
