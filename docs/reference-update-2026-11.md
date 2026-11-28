# Reference lines: what's changed since early 2026

28 Nov 2026. The reference lines on the live projector page haven't changed. This needs your yes before they do.

## For Alexander

### What this is

The five dashed reference lines on the projector were assembled in April 2026. Three of them now have newer published forecasts. The Kokotajlo median has moved by three years. One line (Cotra) never matched what she'd said. Following your suggestion, I've built a version with two reference sets you can switch on separately: the lines as they were in early 2026 and the newest forecasts. It's tested on a local copy of the page with today's responses and ready to go live.

### Old vs new

Each year is the calendar year by which that forecaster gives a 10%, 25%, 50%, 75% or 90% chance (p50 is the median). "Early 2026" is what the page shows now, which doesn't always match its source (see Detail).

| Forecaster | Set | p10 | p25 | p50 | p75 | p90 | Source |
|---|---|---|---|---|---|---|---|
| Kokotajlo | Early 2026 | 2027 | 2028 | 2031 | 2035 | 2050 | AI Futures model, Jan 2026 |
| | **Nov 2026** | 2027 | 2027 | **Sep 2027** | 2028 | 2030 | [AI Futures update, 10 Nov 2026](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the) |
| Metaculus | Early 2026 | 2027 | 2028 | 2030 | 2035 | 2055 | unclear (see below) |
| | **Nov 2026** | 2026 | 2028 | **2030** | 2035 | 2046 | [Metaculus question 5121](https://www.metaculus.com/questions/5121/), today |
| Grace survey | Early 2026 | 2028 | 2033 | 2047 | 2070 | 2100 | 2023 survey |
| | **Nov 2026** | 2027 | 2032 | **2042** | 2076 | 2175 | [2024 survey wave, published Sep 2026](http://aiimpacts.org/wp-content/uploads/2026/09/ESPAI2024.pdf) |
| Ord | Early 2026 | 2028 | 2030 | 2038 | 2060 | 2125 | [Broad Timelines, Mar 2026](https://www.tobyord.com/writing/broad-timelines); restated July 2026, no update |
| Cotra | Early 2026 (now) | 2028 | 2031 | 2035 | 2042 | 2060 | one number (5% by end 2026), rest guessed |
| | Early 2026 (corrected) | 2027 | 2029 | **2031** | 2035 | 2042 | her Oct 2025 – Apr 2026 statements |

How firm each new number is:

- **Kokotajlo:** the median (Sep 2027) and "65% by end of 2027" are published. The other four are my researcher's estimates: his August curve, narrowed until it passes through those two points. This is the closest match to TED-AI, since his group wrote the definition. It assumes nobody deliberately slows AI down, which makes it earlier than an unconditional forecast.
- **Metaculus:** median and quartiles are Metaculus's own published figures (1,859 forecasters, checked in a browser today). p10 and p90 are read off its published curve. The question includes a robotics test, which pushes its dates later than TED-AI, but its test of thinking ability is weaker than TED-AI's, which pulls them earlier. My guess is these roughly cancel. Its median has moved from 2033.4 in early September to 2030.1 today. Worth re-checking on the day.
- **Grace:** p10 and p50 are published. My researcher computed p25, p75 and p90 by re-running the paper's method on the survey's released responses; that re-run lands within half a year of the paper's published median. I didn't repeat it. The survey asks about machines doing every task better and cheaper than people, physical work included. That's a higher bar than TED-AI. These dates run late as a result. The 2026 survey isn't out yet.
- **Cotra:** she's never given a TED-AI median. 2031 is inferred from "probably in the early 2030s" (80,000 Hours podcast, recorded Oct 2025) and her April 2026 table, which puts AI research overtaking humans in early 2031. Her tails are guesses. In November she called new evidence "a major update to very short timelines" but deliberately published no numbers, so even 2031 is probably later than her current view.
- **Ord:** nothing newer. His target ("could take over the world if misaligned") is a higher bar than TED-AI. His dates run late as a result.

### Calls for you

1. **Put the two-set version live with the Nov 2026 values above?** I'd say yes. If you say nothing, the live page stays exactly as it is.

2. **Replace the current Cotra line with her actual statements (median 2035 → 2031)?** This is separate from call 1 and can go live on its own. I'd correct it: the current line puts her four years later than anything she's said. The cost is that anyone who saw the old line sees it move. If you say nothing here, I'll correct it whenever anything else goes live. If nothing does, it stays.

3. **For Kokotajlo's newest line, use estimated tails around his published Sep 2027 median, or his August 2026 curve, which has more published points but a median of Nov 2028?** I'd use the estimates, since the median is what people will compare against and it's 14 months earlier than August's. If you say nothing, I'll use the estimates.

### Decided (no response needed)

- Each set gets its own footer checkbox: "References: early 2026" (light grey dashes) and "References: Nov 2026" (darker dots, labels end "(Nov)"). Both start switched off, as References does now.
- The newest set only has the three forecasters with real updates. Ord and Cotra appear once, in the early set.
- The Table tab always lists both sets under the group average, labelled "early 2026" and "Nov 2026".
- Metaculus stays on question 5121. The "weakly general AI" question (3479) has a weaker bar and a median of Aug 2027.
- The early set otherwise stays as launched. Its small mismatches with the sources barely show at projector scale: Ord p10 2028 vs his 2029, Kokotajlo p75 2035 vs 2037 and p90 2050 vs 2052, Grace p10 2028 vs 2027.
- Metaculus p10 (Jul 2026) is already past, because the question allows for an announcement delay. I've kept the published figure.
- Grace p90 (2175) falls off the right edge of the chart, as Ord's 2125 already does.
- One small change is already live: the Table tab now shows the calendar year a date falls in. Sep 2027 reads 2027. It used to round up to 2028.

---

## Detail (not required reading)

### Where the early-2026 numbers came from

- **Kokotajlo:** a rounded copy of his 26 Jan 2026 TED-AI forecast on aifuturesmodel.com: published p10 2027.4, p50 2030.9, p90 2052.1, with p25 2028.7 and p75 2036.7 read off its curve.
- **Metaculus:** the April note mixed two questions. The "Feb 2028" median was question 3479's ("weakly general AI", a lower bar with no robotics). The robotics caveat was question 5121's (April median 2032.6). The page's p25 to p75 matched neither question then. They happen to match question 5121 today.
- **Grace:** the 2023 survey published only 10% by 2027 and 50% by 2047. The page has 2028 for p10. The other three numbers were filled in.
- **Ord:** his essay says "a median of 2038 and an 80% interval ranging from 3 years to 100 years". From 2026 that's 2029 to 2126. His p25 and p75 aren't stated.
- **Cotra:** "Top-human-expert dominating AI: 5%" by end of 2026 ([AI predictions for 2026](https://www.planned-obsolescence.org/p/ai-predictions-for-2026), Jan 2026), restated in [Hurtling through 2026](https://www.planned-obsolescence.org/p/hurtling-through-2026) (Aug 2026). Nothing else in the current curve traces to her.

### Exact new values, with how each was got

| Line | p10 | p25 | p50 | p75 | p90 |
|---|---|---|---|---|---|
| Kokotajlo, Nov 2026 | 2027.2 est. | 2027.4 est. | 2027.7 published | 2028.4 est. | 2030.0 est. |
| Metaculus 5121, 28 Nov 2026 | 2026.6 from curve | 2028.0 published | 2030.1 published | 2035.1 published | 2046.7 from curve |
| Grace, 2024 wave | 2027 published | 2032 computed | 2042 published | 2076 computed | 2175 computed |
| Cotra, corrected | 2027.5 interpolated | 2029 interpolated | 2031 inferred | 2035 guessed | 2042 guessed |

If you take the Kokotajlo August 2026 curve instead (call 3): 2027.5 / 2028.0 / 2028.9 / 2030.6 / 2034.3, with p10, p50 and p90 published and p25 and p75 read off the curve.

### Sources I checked myself

Each researcher's key figures were checked against a fresh copy of the primary page:

- Kokotajlo: the 10 Nov post's forecast table, downloaded directly. His row gives Sep 2027 as the TED-AI median and 65% by end of 2027. (Its May 2027 is a different milestone, a superhuman AI researcher.)
- Metaculus: question 5121's community forecast and its history, re-downloaded and parsed today.
- Ord: the essay and the [80,000 Hours transcript](https://80000hours.org/podcast/episodes/toby-ord-recursive-self-improvement-agi-timelines/) (recorded 2 July 2026).
- Grace: the paper's sentence "HLMI reaches a 10% chance in 2027 and a 50% chance in 2042".
- Cotra: her quotes plus the [Six milestones](https://www.planned-obsolescence.org/p/six-milestones-for-ai-automation) table image (AI research parity early 2030, supremacy early 2031).

I didn't re-run the Grace refit or the Kokotajlo tail estimates.
