---
title: "Siri AI's Free Limit Reportedly Is 20 Requests a Day. Here's What That Buys."
description: "A leaker found Siri AI's free limit in iOS 27.3 beta 2: 20 tokens per device per day, and one Siri question can cost two. Apple hasn't confirmed the numbers. Here's who hits it and what to do."
pubDate: 2026-12-03T15:15:00.000Z
draft: false
author: "Inside Cupertino"
tags:
  - siri-ai
  - apple-intelligence
  - icloud-plus
  - ios-27-3
  - usage-limits
source:
  name: "pdfu"
  url: "https://pdfu.dev/pcc-vault"
heroImage: "https://images.unsplash.com/photo-1565849904461-04a58ad377e0?w=1600&q=80&auto=format&fit=crop"
heroAlt: "A hand holding an iPhone up in a long blue-gray corridor, the screen showing the camera view of the same hallway"
---

When Apple said Siri AI would have a daily limit, it published multipliers and no numbers. Now a researcher who goes by pdfu has pulled the numbers out of iOS 27.3 beta 2, and they are small: **20 "tokens" per device per day** on the free tier and the 50GB iCloud+ plan.

Treat that as unconfirmed. The figures come from beta 2 code, not from Apple, and Apple's own support page lists no token counts. Apple hasn't published them, and none of the reports we read includes an Apple comment on them, so they could change before release. Apple shipped iOS 27.3 beta 3 on November 30, and as of December 3 no outlet we read has published new token counts from it. We haven't tested the beta ourselves. If you want the background, we covered the [first reveal of the plan tiers](https://insidecupertino.com/articles/siri-ai-daily-limits-icloud-plus-tiers-5b8e1c37/) and Apple's earlier [confirmation that heavy users will pay](https://insidecupertino.com/articles/siri-ai-usage-limits-paid-access-bca4b56f/). This piece is about the numbers, and what they mean for you.

## What pdfu found

A token is one request to Apple's Private Cloud Compute (PCC) servers. A single Siri question can make more than one request, so it can cost more than one token. In pdfu's example, "Find a bookshop near me that's open right now" costs two: one for the first server planner, and one when Siri opens a session with a second, more powerful planner.

These are the standard daily allowances per device, as reported by [Cult of Mac](https://www.cultofmac.com/news/siri-ai-usage-limits-tokens-ios-27-3-beta), [Notebookcheck](https://www.notebookcheck.net/iOS-27-3-beta-reveals-how-Apple-s-daily-Siri-AI-usage-limits-work.1461666.0.html), and [iClarified](https://www.iclarified.com/103863/how-siri-ais-daily-limits-work-in-ios-273) from pdfu's work:

| Category | Free or 50GB, per device per day |
| --- | --- |
| Siri AI | 20 tokens |
| Image Playground and generative Photos edits | 10 tokens |
| Shortcuts, AFM Cloud model | 5 tokens |
| Third-party apps using Apple's Foundation Models via PCC | 5 tokens |
| Shortcuts, AFM Cloud Pro model | 0 tokens (5 on the 200GB plan) |

The categories are separate pools, so using up your image tokens doesn't stop Siri, according to Cult of Mac. Apple's [support page](https://support.apple.com/en-us/127901) confirms the structure: each device has its own daily limit per feature category, limits reset "around midnight in your current time zone," and they "do not roll over." It confirms nothing about the counts.

## What 20 a day means in practice

pdfu writes that on the free or 50GB plans the Siri AI limit drops 94% in 27.3, "from 320 to 20 requests a day." Our check: 20 is 6.25% of 320, a 93.75% cut, so 94% is a fair rounding. We couldn't verify the 320 figure for 27.2 anywhere but pdfu, and Apple's page says increased access starts with the 27.3 release.

Our arithmetic on what 20 buys: at best 20 single-request questions a day, and as few as 10 if each costs two tokens like the bookshop query. Three things can make it feel tighter:

- **Not every Siri request counts.** Apple says that when you hit the limit you can "still make everyday Siri requests" like "Set a timer for 3 minutes." Only advanced requests, the multi-step and personal-context kind, are metered.
- **Opening chats may cost tokens.** pdfu writes: "Every new Siri chat currently uses one or more requests, even when answered on device. Viewing an old chat also uses a request. I expect this to get fixed soon."
- **Tokens can be wasted.** Cult of Mac reports that Siri opens a warmup session that uses a cached token, and the token is gone even if your iPhone ends up handling the request locally. It says Apple should be working on a fix.

## Who hits it

This is our judgment, not data. Someone who uses Siri for timers, texts and music will likely never notice. Someone who treats Siri AI as a chat assistant, asking follow-ups, summarizing notes and drafting messages, could burn 20 tokens in a handful of conversations. Limits are per device, so an iPhone, iPad and Mac each have their own, and Cult of Mac reports that a Mac can't spend tokens stored on your iPhone.

## How to stretch it

- **Keep simple things simple.** Short commands can be handled on device. pdfu says "Skimmer" requests run predetermined tool flows entirely on device, so "there's no limit for those requests." In pdfu's routing tests, "Play Coldplay" was a Skimmer request while "Put on some Coldplay" went to PCC. That routing is from a beta classifier and can change.
- **Don't open old chats just to look.** If pdfu is right about the bug, that costs a token. Wait for the fix.
- **Spread work across devices.** Each device has its own 20. This is our inference from Apple's per-device rule.
- **Use the separate pools.** Image tokens don't draw from Siri's. pdfu notes a Clean Up (High Quality) request counts as one of your 10 image requests.

## Is iCloud+ worth it for Siri alone?

Apple's [iCloud page](https://www.apple.com/icloud/) lists US monthly prices: 50GB at $0.99, 200GB at $2.99, 2TB at $9.99, 6TB at $29.99 and 12TB at $59.99. Apple's multipliers are "up to" 2x for 200GB and 5x for 2TB. The beta numbers, per Cult of Mac and iClarified, fit that: 200GB adds 20 tokens (40 total) and 2TB adds 80 (100 total).

The 2TB plan's 100 is not 100 per device. Per Cult of Mac and iClarified, each device spends its own 20 first, then everyone on the account and in your Family Sharing group draws on one shared extra pool of 80, first come, first served. pdfu's example fits that reading. With three devices on 2TB, 3 x 20 + 80 = 140 a day (our arithmetic matches pdfu's 140). The 50GB plan adds nothing for Siri.

Our math on value, using Apple's prices and the reported beta numbers:

- **200GB, $2.99 a month:** 20 extra shared tokens, roughly 10 more two-token questions a day for about $36 a year.
- **2TB, $9.99 a month:** 80 extra shared tokens, roughly 40 more two-token questions a day for about $120 a year.

Our take: if you already pay for 200GB or 2TB for storage, this is a free upgrade. If you don't, paying for Siri alone is hard to justify before 27.3 ships, because the numbers can change and the chat counting looks buggy. If you do hit the wall repeatedly after release, 200GB is the cheapest way to find out.

## Where you can't pay for more

Apple's page says increased access to Siri AI with iCloud+ "is not available in Brazil, the EU, UK, or South Korea." For other select Apple Intelligence features, it adds China to that list. The page doesn't say what limits apply in those places, and we won't guess. Cult of Mac also reports metering runs in 16 countries and that the list could change by server update.

## What to watch before 27.3 ships

- **Does Apple publish its own numbers?** Today only the multipliers are official.
- **Does 20 survive?** Apple has now shipped beta 3, and [MacRumors](https://www.macrumors.com/2026/11/30/apple-releases-ios-27-3-beta-3/) still says 27.3 is expected in December. No new published counts have appeared from beta 3, but the figures could still shift before release.
- **Is the chat counting fixed?** That would change how fast 20 disappears.
- **Does cost-based accounting arrive?** pdfu says it's coming, "so simple requests may use less of your allowance." Cult of Mac says the code is in the beta but no metered features use it yet.
- **Whether "generous" holds up.** Apple's support page calls the Siri AI allowance "generous." If 20 holds, we'll see how users judge that.
