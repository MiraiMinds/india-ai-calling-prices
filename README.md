# AI calling prices in India

What AI voice agent (AI phone calling) companies selling in India publish as their per-minute price. Every row is copied from that company's own pricing page, with the URL and the date we read it. Nothing comes from blogs, reviews or sales quotes.

Last read: **4 November 2026**. 14 India-priced companies, 7 global platforms, 9 companies with no public price.

**Disclosure.** This sheet is kept by [Mirai Minds](https://voice.miraiminds.co), which sells AI phone agents in India (Voice Infra), so we are one of the rows. Our row follows the same rule as everyone else's: it is what our pricing page says.

## Files

- [`prices.csv`](prices.csv) and [`prices.json`](prices.json): one row per company, with `lowest_published_rate`, `what_the_rate_needs`, `pay_as_you_go_rate`, `phone_line`, `billing`, `source_url` and `checked_on`.
- The same data as a readable page: [AI voice agent pricing in India](https://voice.miraiminds.co/guides/ai-voice-agent-pricing-india).

## The lowest published rate, and what it needs

Prices exclude GST. Currency as published.

| Company | Lowest published rate | What that rate needs | Phone line |
| --- | --- | --- | --- |
| Voice Infra (Mirai Minds) | ₹1/min, T1 | ₹1,00,000 monthly commitment | ₹0.30/min on T1; included on T3 (₹3) and T5 (₹5, pay as you go) |
| Raya | ₹1/min | Monthly commitment, amount not published | Included |
| Tellco AI | ₹1.80/min, Pro | 8,000 minutes a month (commit) | Not stated |
| TaskVox | ₹2/min | One-time recharge of ₹10,001 to ₹50,000 | Included |
| Sarvam AI Voice Agents | ₹3/min, Business | ₹1,99,999 minimum subscription | ₹0.20 per 30 s, or bring your own |
| Voizematic | ₹3/min | Above 1,00,000 minutes a month | Not stated |
| Tabbly | ₹3/min | Large committed volumes | Not stated |
| CallMissed | ₹4/min | None | Separate |
| Outpero | ₹5/min | None | Number ₹649/month |
| Ringg AI | ₹6/connected min | None | Included |
| OyeHello | ₹6/min | None | Number ₹499/month |
| Voni AI | ₹6/min | None | Virtual number included |
| Bolna | 6¢/min (₹5.52 shown) | Prepaid credit | Added per minute |
| Smallest.ai Atoms | $0.09–$0.21/min | None | Number $10/month |
| Vapi | $0.05/min hosting | None | Carrier extra; models at cost |
| Retell AI | $0.07–$0.31/min | None | Depends on setup |
| Bland AI | $0.12/min, Build | $299/month platform fee | Billed separately |
| ElevenLabs Agents | $0.08/additional min | Plans from $6/month | At cost |
| Deepgram Voice Agent API | $0.075/min | None | Not mentioned |
| Cartesia | $0.03/min | Plan | $0.014/min on their number |
| Plivo AI Agents | $0.03/min | None | Extra |

No per-minute price on the pages we read: Gnani.ai, Exotel, Ozonetel, Haptik, Yellow.ai, SquadStack, MyOperator, Convin, Synthflow.

## Method

1. Open the company's own pricing page (or its official pricing docs).
2. Copy the lowest per-minute rate it prints, the plan, and any commitment, minimum or recharge that rate needs.
3. Note whether the phone line is in the rate, and how a call is counted (seconds, blocks, started minutes).
4. Re-check the exact string in the page's served HTML before publishing.

Rates are re-read every month. If a row is wrong or out of date, open an issue with the link, or write to sneh@miraiminds.co, and we'll correct it.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it however you like; please link back to this repository or to the page above.
