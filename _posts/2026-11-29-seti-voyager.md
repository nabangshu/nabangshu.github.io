---
title: "What would an alien signal look like? Practising on Voyager 1"
summary: "Scientists listen to the sky for signals from other civilisations. I took real data from one of these searches and found a spacecraft 20 billion km away."
category: space
tags: [SETI, Voyager, radio, data]
charts: true
image: /assets/img/posts/seti-voyager-card.png
description: "Using real Breakthrough Listen data, we find Voyager 1's radio signal among a million channels, and see the three clues that separate a human-made signal from natural noise."
---

If aliens were sending us a radio message, how would we know?

This isn't just a science-fiction question. Scientists have been listening for such signals since 1960.
Today the biggest search, **Breakthrough Listen**, uses some of the largest radio telescopes
on Earth, and it shares its data with anyone who wants to look.

But how do you test an alien detector without aliens? You point it at something that is
definitely artificial and very, very far away. In 2016, Breakthrough Listen pointed the Green Bank
Telescope in the USA, a dish 100 metres across, at **Voyager 1**.

<div class="stats">
  <div class="stat"><b>1977</b><span>Voyager 1 is launched</span></div>
  <div class="stat"><b>20 billion km</b><span>its distance when this data was recorded</span></div>
  <div class="stat"><b>~20 watts</b><span>its radio power, about the same as a fridge bulb</span></div>
</div>

Voyager 1 is the farthest human-made object. When this recording was made, its radio signal took
**19 hours** to reach us. This month, its distance passed one light-day: a signal sent today
arrives tomorrow. And it is still talking to us with a radio about as strong as a small light bulb.

I downloaded the same five-minute recording and went looking for it.

## A million radio stations, almost all of them empty

Think of an old radio with a tuning dial. The telescope's receiver works the same way, except it
splits the sky's radio noise into **over a million tiny channels** and records all of them at once.

<figure class="chart" data-chart="/assets/data/seti-voyager.json" data-key="band"></figure>

Almost every channel holds nothing but **hiss**: the background noise from space, the atmosphere
and the telescope's own electronics. Then, in one spot, a needle shoots up to about 30 times the
background. That is Voyager.

## Clue 1: it's narrow

Natural radio sources, like stars and clouds of gas, spread their energy across a wide range of
channels. They sound like the roar of a waterfall. A radio transmitter does the opposite: it puts
its power into one precise spot on the dial, like a **whistle**.

As far as we know, nature doesn't make radio signals this narrow. Machines do. So narrowness is the
first fingerprint of technology.

<figure class="figure">
  <p class="fig-title">Voyager's signal: one main tone and two side tones</p>
  <p class="fig-sub">Each row is a moment in time, from top to bottom. Darker means louder.</p>
  <picture>
    <source srcset="/assets/img/posts/seti-voyager-three-phone-dark.png" media="(max-width: 520px) and (prefers-color-scheme: dark)">
    <source srcset="/assets/img/posts/seti-voyager-three-phone-light.png" media="(max-width: 520px)">
    <source srcset="/assets/img/posts/seti-voyager-three-dark.png" media="(prefers-color-scheme: dark)">
    <img src="/assets/img/posts/seti-voyager-three-light.png" alt="A picture of radio channels over five minutes, mostly faint speckle, with three thin dark vertical lines: Voyager's main tone in the middle and two side tones about 22 kHz on either side.">
  </picture>
  <figcaption class="fig-note">Breakthrough Listen data, Green Bank Telescope, 19 September 2016.</figcaption>
</figure>

When we zoom in, Voyager's signal is actually three thin lines. The middle one is its main tone.
The two side tones carry Voyager's **data**, the readings from its instruments, sent back to Earth.

## Clue 2: it drifts

Zoom in further on the main tone and something interesting happens.

<figure class="figure">
  <p class="fig-title">The tone slowly slides down the dial</p>
  <p class="fig-sub">The same main tone, zoomed in. In five minutes it moves by about 100 vibrations per second.</p>
  <picture>
    <source srcset="/assets/img/posts/seti-voyager-tilt-phone-dark.png" media="(max-width: 520px) and (prefers-color-scheme: dark)">
    <source srcset="/assets/img/posts/seti-voyager-tilt-phone-light.png" media="(max-width: 520px)">
    <source srcset="/assets/img/posts/seti-voyager-tilt-dark.png" media="(prefers-color-scheme: dark)">
    <img src="/assets/img/posts/seti-voyager-tilt-light.png" alt="A zoomed-in picture of the main tone: a bright diagonal line that moves steadily to the left from the top of the picture to the bottom, over five minutes.">
  </picture>
  <figcaption class="fig-note">Each step down is about 18 seconds.</figcaption>
</figure>

The line is tilted. Over five minutes, Voyager's tone slowly slides down the dial.

Voyager isn't changing its radio. **We are moving.** You've heard this effect with an ambulance: its
siren sounds higher as it comes towards you and lower as it goes away. The same happens with radio
waves. The Earth spins, carrying the telescope at about 1,300 km/h, and it also moves around the
Sun. As the telescope turns away from Voyager, the tone drops, little by little.

Here's the nice part. Knowing only where the telescope is, the time, and where Voyager was in the
sky, you can **calculate** how fast the tone should slide. I got 0.378 vibrations per second, every
second. The tone in the data slid at 0.374. The prediction and the measurement agree within about
1%.

This is the second fingerprint. A signal from a distant planet would have to drift like this,
because we are spinning and they would be moving too. Most radio interference made on Earth
(phones, Wi-Fi, radar) moves along with the telescope, so it doesn't drift the same way.

## Letting the computer search

Nobody can stare at a million channels. Breakthrough Listen uses software called
**turboSETI** that tries every channel and every possible drift, and flags anything narrow and
loud enough to stand out from the hiss.

I ran it on the same file. Out of more than a million channels, it flagged **exactly three
signals**: Voyager's main tone and its two side tones. Its estimate of the drift, 0.378, matched the
prediction exactly. If this were a real alien search, we would now have three candidates to
check.

## Clue 3: look away, then look back

Narrow and drifting is still not enough. Satellites also make narrow, drifting signals, and they
are everywhere.

So Breakthrough Listen uses a simple test: look at the target star for five minutes, then at a
different star, then back again, several times. **A signal from the target should appear only when
the telescope points at it.** If a signal is still there when you look away, it is coming from
around us, not from that star.

The file I used is a single five-minute recording, so I couldn't do this test here. But that test
is what ends almost every "alien signal" story. In 2020 it took a full year to show that a
promising signal from our nearest star, Proxima Centauri, was actually interference from Earth.
That will be my next space post.

## So what would an alien signal look like?

Something like Voyager:
1. **Narrow:** a whistle, not a roar.
2. **Drifting:** sliding along the dial as the Earth spins.
3. **Only there when we look:** it disappears when the telescope turns away.

We have been listening for more than 60 years, and no signal has passed all three tests so far.
But we have only searched a tiny part of the sky, at a tiny number of channels, for a tiny amount
of time. And now you know what we are looking for.

<details class="methods">
<summary>How I did this</summary>

<p><strong>Data.</strong> Breakthrough Listen's public test file
<code>Voyager1.single_coarse.fine_res.h5</code>: one coarse channel from the Green Bank Telescope,
19 September 2016, 18:46 UTC. 16 spectra of 18.25 s each (292 s), 1,048,576 fine channels of
2.79 Hz, covering 8418.46–8421.39 MHz (X band).</p>

<p><strong>Band chart.</strong> For each channel, the loudest of the 16 spectra divided by a smooth
running median of the time-averaged spectrum (which removes the filter's bandpass shape). Shown as
the maximum within 400 display bins. The central channel of the coarse channel has a known
instrumental spike (the "DC bin") and was removed.</p>

<p><strong>Drift.</strong> The peak channel of the carrier (8419.297 MHz) was tracked in each spectrum
and fitted with a straight line: −0.374 Hz/s, about −103 Hz over the observation. The expected
drift is the rate of change of the telescope's line-of-sight velocity towards Voyager's position
(RA 17h10m04s, Dec +12°11′), from Earth's rotation and orbit, computed with Astropy's
barycentric correction for Green Bank: −0.378 Hz/s. Voyager's own acceleration is negligible.</p>

<p><strong>Search.</strong> turboSETI (Enriquez et al. 2017), maximum drift ±4 Hz/s, signal-to-noise
threshold 10. Three hits: the carrier (drift −0.378 Hz/s, S/N 246) and the two telemetry sidebands
at ±22.4 kHz (drift −0.398 Hz/s, S/N about 31).</p>

<p><strong>Distances.</strong> Voyager 1's distance from Earth is from NASA JPL Horizons: 136.3 AU
(20.4 billion km, 18.9 light-hours) at the time of the recording, and 173.2 AU (25.9 billion km,
24.0 light-hours) on 21 November 2026.</p>

<p>Code: Python with <code>blimpy</code>, <code>turbo_seti</code> and <code>astropy</code>.</p>
</details>
