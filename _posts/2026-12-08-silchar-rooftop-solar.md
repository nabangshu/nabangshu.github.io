---
title: "Rooftop solar in Silchar: your bill matters more than the clouds"
summary: "The monsoon blocks a third of Silchar's summer sunlight. A 3 kW system still pays for itself in about 5 years, if your bill is big enough."
category: energy
region: Silchar, Assam
tags: [solar, rooftop, payback, data]
charts: true
image: /assets/img/posts/silchar-solar-card.png
description: "25 years of satellite sunlight, APDCL's 2026 tariff and the PM Surya Ghar subsidy: how long rooftop solar takes to pay for itself in Silchar, and what size to buy."
---

Everyone in Silchar has heard the pitch by now: put solar panels on the roof, the government pays
part of it, and your electricity bill disappears. The usual worry is the weather. Barak Valley
spends half the year under monsoon clouds. Can panels really pay for themselves here?

I ran the numbers with 25 years of satellite sunlight data for Silchar, APDCL's current tariff, and
the PM Surya Ghar subsidy. Short answer: the clouds matter much less than people think. **What
matters is how much electricity you use.**

<div class="stats">
  <div class="stat"><b>~11 units</b><span>a day from a 3 kW system, averaged over the year</span></div>
  <div class="stat"><b>₹85,800</b><span>central subsidy for 3 kW in the North-East</span></div>
  <div class="stat"><b>~5 years</b><span>payback for a home using 300 units a month</span></div>
</div>

## How much sun does Silchar get?

<figure class="chart" data-chart="/assets/data/silchar-solar.json" data-key="sunlight"></figure>

On a clear day, the summer sun in Silchar is strong. But from May to September, clouds block
**26–37% of the sunlight** that would otherwise reach the ground. In winter they block less than
10%.

The result is that Silchar's sunlight is fairly flat across the year. The sunniest months are
March and April. The dullest are December and January, because the sun is low, and June, because
of the clouds.

## What a 3 kW system makes

<figure class="chart" data-chart="/assets/data/silchar-solar.json" data-key="output"></figure>

Panels are usually tilted towards the south, which helps a lot in winter when the sun is low. A
3 kW system tilted at 25° would make about **3,900 units a year**, or 1,300 units for every kW.
The best month is March (about 380 units) and the worst is June (about 260).

That summer dip is exactly when people run fans and ACs the most. But with **net metering**, it
doesn't matter much: the extra units you send to the grid in winter are credited and used up in
summer. APDCL settles the account once a year.

<figure class="chart" data-chart="/assets/data/silchar-solar.json" data-key="years"></figure>

Bad years are not very bad. Over 25 years, the worst year produced 4% less than average and the
best 5% more. A wet year will not break the investment.

## What it costs

- **Price:** installers in Assam quote roughly ₹50,000–75,000 per kW. I used **₹60,000 per kW**,
  so ₹1.8 lakh for 3 kW.
- **Subsidy:** the North-East gets a higher central subsidy under PM Surya Ghar: ₹33,000 per kW for
  the first 2 kW and ₹19,800 for the third. That is **₹85,800 for 3 kW**, so you pay about
  ₹94,000.
- **Running costs:** about ₹1,000 a year for cleaning, and a new inverter in year 12
  (₹15,000–25,000).

## What it saves

APDCL's domestic tariff (2026–27, after the state subsidy) rises in slabs:

| Units per month | Price per unit |
|---|---|
| First 120 | ₹4.25 |
| 121–240 | ₹6.30 |
| 241–300 | ₹7.20 |
| 301–500 | ₹7.40 |
| Above 500 | ₹8.19 |

Solar removes your **most expensive units first**. A family using 300 units a month pays about
₹20,000 a year in energy charges, and a 3 kW system wipes out almost all of it. A family using 100
units a month pays only ₹5,100 a year, mostly at the cheapest rate. There just isn't much bill to
save.

## So, is it worth it?

Years to get your money back, by monthly use and system size:

| Your use (units/month) | 1 kW | 2 kW | 3 kW |
|---|---|---|---|
| 100 | **6.6** | 18 | never |
| 150 | 5.2 | **7.3** | 16 |
| 200 | 4.3 | **4.8** | 8.4 |
| 300 | 3.4 | 3.6 | **4.8** |
| 400 | 3.2 | 3.2 | **4.0** |
| 500 | 3.0 | 3.0 | **3.6** |

*Bold: the size that makes the most money over 25 years. Panels last about 25 years.*

Three things stand out.

1. **For most homes, solar pays off quickly.** With the North-East subsidy, a well-sized system
   pays for itself in 3–7 years and then gives about 20 years of nearly free electricity. A
   300-unit home with 3 kW saves roughly **₹3.5 lakh** over 25 years after all costs.
2. **Oversizing is the main way to lose money.** If you use 100 units a month, a 3 kW system makes
   almost three times what you use. I assume the leftover units at the end of the year earn
   nothing (see the caveats below), so the extra panels never pay off.
3. **A rough rule for Silchar:** 1 kW for every 100–110 units you use a month. Check your
   last 12 bills, not just one summer bill.

How sensitive is this? For the 300-unit home with 3 kW, payback is 4.8 years in my base case. It
becomes 3.3 years if you pay ₹50,000 per kW and 7.2 years at ₹75,000 per kW. In the cloudiest year
of the last 25, it is 5.0 years. Some installers also advertise an extra **Assam state subsidy**
of up to ₹45,000. I couldn't find the official notification. If it applies to you, payback falls
to about 2.5 years.

## Before you call an installer

- **Solar won't help during power cuts.** A normal grid-connected system switches itself off
  when the grid goes down, for the safety of linemen. For backup you need a battery (a "hybrid"
  system), which costs more. My [Guwahati outage post](/writing/2026/11/21/guwahati-power-outages/)
  has more on how often the power actually goes.
- **The leftover units are uncertain.** In 2026, APDCL asked to stop paying for surplus solar units
  at the end of the year. The regulator (AERC) said no for now, in an
  [interim order in August 2026](https://solarquarter.com/2026/08/11/aerc-directs-apdcl-to-continue-rooftop-solar-applications-under-existing-net-metering-rules-in-assam/),
  but the rules could change. Another reason not to oversize.
- **Shade kills output.** A neighbour's building, a water tank or a tree on the south side can cut
  production more than the monsoon does.
- **Your sanctioned load** may need to be raised to match the system. AERC has directed APDCL to
  do this automatically for systems up to 10 kW.

<details class="methods">
<summary>How I did this</summary>

<p><strong>Sunlight.</strong> Daily all-sky and clear-sky solar radiation on a horizontal surface for
24.83° N, 92.80° E, 2001–2025, from <a href="https://power.larc.nasa.gov/">NASA POWER</a>
(satellite-based, about 50 km resolution). Silchar averages 4.6 kWh/m² per day.</p>

<p><strong>Tilted panels.</strong> Converted to a south-facing surface tilted at 25° using the
standard daily method in Duffie &amp; Beckman (Erbs diffuse fraction, isotropic sky, ground
reflectance 0.2). The tilt adds about 8% over the year, mostly in winter.</p>

<p><strong>Output.</strong> Tilted sunlight × system size × 0.72. The 0.72 covers heat, dust,
wiring, inverter and mismatch losses. Panels lose 0.7% of output a year.</p>

<p><strong>Household use.</strong> Monthly use follows a simple seasonal pattern, about 20% above
the yearly average from May to August and 20% below in December to February.</p>

<p><strong>Bill savings.</strong> Each month I compare the energy charge with and without solar,
using APDCL's effective LT-II Domestic-A tariff from 1 April 2026
(<a href="https://www.apdcl.org/website/docs/acts_and_rules/TariffnoticeforFY2026-27.pdf">tariff notice</a>).
Surplus units are banked to later months. Units still left at the end of the year are valued at
zero. Fixed charges don't change with solar and are left out. Tariffs are held flat; if they
rise 3% a year, paybacks get shorter.</p>

<p><strong>Subsidy.</strong> PM Surya Ghar central financial assistance for special-category
states (<a href="https://rsdebate.nic.in/bitstream/123456789/758298/1/PQ_267_11032025_S124_p32_p44.pdf">Rajya Sabha answer, March 2025</a>):
₹33,000/kW for the first 2 kW and ₹19,800 for the third.</p>

<p><strong>Not included.</strong> Loan interest, shading, roof work, and any state top-up subsidy.
This is an estimate for a typical roof, not a quote for yours.</p>
</details>
