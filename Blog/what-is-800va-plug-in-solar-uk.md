---
title: "800VA vs 800W: What the Plug-In Solar Limit Actually Means"
slug: what-is-800va-plug-in-solar-uk
excerpt: "Why the UK's plug-in solar rules cap you at 800VA, not 800W — and why that distinction matters more than most buyers realise."
date: 2026-12-18
category: Getting Started
cluster: 800va-vs-800w
---

If you've spent any time reading about plug-in solar in the UK, you'll have seen two numbers thrown around almost interchangeably: 800W and 800VA. Most retailer listings use them as if they mean the same thing, and for a lot of buyers they effectively do. But the legal limit under SI 2026 No. 848 — the statutory instrument that made plug-in solar legal on 27 August 2026 — is written in VA, not watts, and understanding why avoids a surprisingly common source of confusion when you're comparing kits.

## VA and watts aren't quite the same thing

Watts measure real power — the energy actually doing useful work. Volt-amps (VA) measure apparent power — the product of voltage and current, without accounting for how in-phase they are. For a purely resistive load, the two numbers are identical. For anything with reactive components, VA will be slightly higher than watts, because some of that apparent power isn't converting into usable energy.

A solar micro-inverter feeding power into your home's AC circuit is not a perfectly resistive device, so its VA output and its real-power (watt) output can differ slightly — usually by a few percent, rarely enough to notice in everyday use. Regulators chose VA for the 800VA/3.5A limit because it's the figure that matters for the electrical infrastructure: fuses, plugs and wiring respond to current and apparent power, not to how "useful" that power is. That's also why the limit is expressed as a pair — 800VA *and* 3.5A — rather than either figure alone.

## Why retailers label kits "800W" anyway

In practice, the vast majority of compliant plug-in microinverters are rated close enough to unity power factor that 800VA and 800W are functionally interchangeable for marketing purposes, and "800W kit" is simply more intuitive to shoppers than "800VA kit." You'll see both terms used for the same products across B&Q, Currys, Screwfix and Amazon UK listings. What actually matters for compliance isn't the label on the box — it's whether the inverter itself carries G98 approval and sits within the registered limits on the [ENA-compliant device register](/blog/uk-compliant-plug-in-solar-devices-live). Our guide on [how to spot a non-compliant plug-in solar kit](/blog/how-to-spot-non-compliant-plug-in-solar-kit-uk) goes into more detail on what to check before buying.

## Why the distinction occasionally matters

There are a few situations where the VA/W gap is worth knowing about rather than ignoring:

**Comparing manufacturer spec sheets.** If you're cross-shopping inverters and one lists its output in watts while another lists VA, don't assume a straight comparison is fair. A small percentage difference either way is normal and not something to worry about, but it explains why two "800W-class" products can show slightly different numbers on their own datasheets.

**Understanding the 3.5A figure.** The 3.5A current limit is derived from 800VA at UK mains voltage (230V), not from 800 real watts — another reason the regulation is framed around VA rather than watts. If you're trying to understand [why the 5A fuse matters](/blog/plug-in-solar-5a-fuse-blown-what-it-means-uk) in your plug-in solar setup, this is the underlying arithmetic: 800VA ÷ 230V ≈ 3.5A, with headroom built in via the fuse rating rather than the inverter's own limit.

**Reading your generation data.** Your in-home smart meter and any app monitoring (EcoFlow's app, for instance) report real energy delivered — kWh, which comes from watts, not VA. So even though the legal ceiling is framed in VA, what you actually see on your bill and in your monitoring app is a watt-hour measurement. This is one reason your [smart meter might show slightly different numbers](/blog/smart-meter-not-showing-solar-generation-uk) than you'd calculate from the inverter's VA rating alone.

## It doesn't change what you're allowed to buy

None of this changes the practical shopping advice: look for a kit that is explicitly G98-approved, rated at or under the 800VA/3.5A ceiling, fitted with a standard BS 1363 plug, wired through a 5A fuse, with no battery sitting inside the plug circuit and no extension leads between the inverter and the socket. Our [plug-in solar buying checklist](/blog/plug-in-solar-buying-checklist-uk) and the [legal status overview](/blog/is-plug-in-solar-legal-uk) cover those requirements in full, and the [plug-in microgenerator explainer](/blog/plug-in-microgenerator-uk-what-is-it) is worth reading if you want the full legal picture behind the term DESNZ uses in the regulation itself.

<div class="product-card featured">
<div class="pc-accent"></div>
<div class="pc-badge">Editor's pick</div>
<div class="pc-name"><a href="https://www.awin1.com/cread.php?awinmid=51797&awinaffid=2846734&ued=https%3A%2F%2Fuk.ecoflow.com%2Fpages%2Fstream-balcony-solar-system" target="_blank" rel="noopener noreferrer sponsored">EcoFlow STREAM Balcony Kit</a></div>
<div class="pc-price">From ~£399</div>
<ul class="pc-features">
<li>G98-approved microinverter rated within the 800VA/3.5A limit</li>
<li>Standard BS 1363 plug, no extension lead needed</li>
<li>App-based monitoring in real watts and kWh, not VA</li>
<li>Listed on the ENA compliant device register</li>
</ul>
<div class="pc-cta"><a href="https://www.awin1.com/cread.php?awinmid=51797&awinaffid=2846734&ued=https%3A%2F%2Fuk.ecoflow.com%2Fpages%2Fstream-balcony-solar-system" target="_blank" rel="noopener noreferrer sponsored">View on EcoFlow UK &rarr;</a></div>
<div class="pc-disclaimer">Affiliate link — we may earn a small commission at no cost to you.</div>
</div>

## If you're notifying your DNO

Whichever figure a product markets itself with, your [G98 DNO notification](/blog/g98-notification-guide-uk-homeowners) should reference the inverter's actual rated output as stated on its approval documentation — not a rounded marketing number. If a listing's wording leaves you unsure which figure to quote, the manufacturer's G98 certificate (available for every device on the ENA register) always states the precise VA and current rating used for approval.

### Is an "800W" plug-in solar kit actually legal if it's rated 800VA?

Yes — the legal limit itself is 800VA, so a kit genuinely rated at 800VA (which most "800W" kits are) is within the limit regardless of which unit the retailer's marketing copy uses. What matters is the inverter's actual G98 approval rating, not the label on the box.

### Does the VA/watt difference affect how much I actually generate?

Barely. For the microinverters used in UK-compliant plug-in kits, the power factor is close enough to 1 that the difference between VA and real watts delivered is small — a few percent at most, and not something that changes your practical generation or savings expectations.

### Where can I check an inverter's exact approval rating?

The [ENA compliant device register](/blog/uk-compliant-plug-in-solar-devices-live) lists every G98-approved plug-in microinverter along with its registered capacity, so you can check the precise rating behind any kit before buying rather than relying on a retailer's rounded figure.
