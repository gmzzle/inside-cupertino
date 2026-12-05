---
title: "Your iPhone Quietly Watermarks AI Edits Now. Even Your Real Photos Can Get Tagged."
description: "Since iOS 27.2, Clean Up, Extend, Spatial Reframing and Image Playground add an invisible Google SynthID watermark. What gets tagged, what doesn't, and how to check."
pubDate: 2026-12-05T15:15:00.000Z
draft: false
author: "Inside Cupertino"
tags:
  - apple-intelligence
  - photos
  - ios-27
  - privacy
  - ai
source:
  name: "Apple Support"
  url: "https://support.apple.com/en-us/149520"
heroImage: "https://images.unsplash.com/photo-1452587925148-ce544e77e70d?w=1600&q=80&auto=format&fit=crop"
heroAlt: "Vintage film camera resting on an old map beside three printed photographs of landmarks"
---

If you've used Clean Up to erase a stranger from a vacation shot since updating to iOS 27.2, that photo may now carry a hidden label saying AI touched it. You can't see it, and nothing about the picture looks different. But a detector can read it.

Apple spells this out in a [support document](https://support.apple.com/en-us/149520) published November 5. Starting with iOS 27.2, iPadOS 27.2, macOS 27.2 and visionOS 27.2, some Apple Intelligence tools add an invisible watermark from SynthID, Google's system for marking AI-generated and AI-edited content. The feature has been live since iOS 27.2 shipped on October 26 (we [flagged it briefly](/articles/ios-27-2-security-fixes-siri-ai-languages-98c430c0/) in our release roundup), but new write-ups this week from [9to5Mac](https://9to5mac.com/2026/12/03/ios-27-2-adds-apple-photos-invisible-watermark-feature-heres-how-it-works/) and [Macworld](https://www.macworld.com/article/3306508/your-iphone-puts-invisible-ai-watermarks-on-your-photos-now-heres-how-to-see-them.html) are a good reason to look at what it actually means for your library.

## What gets tagged

Apple lists exactly five tools:

- **Clean Up** in Photos
- **Extend** in Photos
- **Spatial Reframing** in Photos
- **Image Playground**
- **Image Wand**

The last two make new images from scratch, so a watermark there is no surprise. The first three are the interesting ones. They work on photos you actually took. As 9to5Mac points out, the watermark goes onto genuine photos in your library when you edit them with Clean Up, Extend or Spatial Reframing.

There's one wrinkle. In [MacRumors' testing](https://www.macrumors.com/2026/10/26/iphone-synthid-watermarks/), Extend and Reframe edits came back watermarked, but Clean Up seemed to depend on how big the edit was. Small Clean Up fixes came back with no watermark, and larger ones did. Apple's document doesn't mention any size threshold, so treat any Clean Up edit as one that might be tagged.

## What doesn't

Apple's list stops at those five tools. Other Photos edits aren't on it, and neither are other Apple Intelligence features. Macworld ran an unedited iPhone photo through the detector, and it came back with no credentials to verify.

Older edits are safe too, at least for now. Apple says images you created or edited before updating to 27.2 won't carry a SynthID watermark unless you edit them again with one of the listed tools.

## Your real photo now reads as "AI-edited"

This is the part that's easy to miss. A family photo where you used Clean Up to remove a trash can is still a real photo. As far as a SynthID detector is concerned, though, it's now an image that AI modified, because it was. The watermark doesn't say how much changed. It just says AI was involved.

For most people this won't matter day to day. It's worth knowing if you ever submit photos where authenticity counts: a photo contest with no-AI rules, an insurance claim, a news tip, or a listing photo. If you used Clean Up on the original, someone running a check could see the AI flag. Keep the unedited version in case you need it.

## How to tell what you've done

Apple says the watermark is imperceptible and doesn't change how the image looks. There's no SynthID reader on the iPhone. Macworld notes, though, that the photo's Info panel in Photos shows a label when it's been edited with one of these tools. That's the quickest way to check your own pictures.

To check for the watermark itself, Apple points you to [synthid.com](https://synthid.com). Here's the process based on Macworld's walkthrough:

1. Save a copy of the photo somewhere easy to find, such as your desktop or the Files app.
2. Go to synthid.com in a browser and sign in. Macworld says you can use an Apple account (with Apple's private relay option), a Google account or a ChatGPT login.
3. Upload the image and follow the on-screen steps to see the result.

Two things to keep in mind. First, you're uploading the photo to a website to check it, so think twice before sending something personal. Second, a clean result doesn't prove an image is real. Macworld notes that SynthID can only confirm images from developers it has partnered with. When Macworld uploaded an illustration made with ChatGPT, the detector couldn't confirm it was AI-generated and only said it might be.

## The Cupertino angle

*Analysis:* Apple putting a Google technology inside its own Photos app stands out, but the reasoning is fairly clear. MacRumors reports that SynthID works at the pixel level rather than as metadata, and Google says it doesn't hurt image quality and is designed to survive cropping, filters and compression. Metadata tags disappear the moment someone screenshots an image or a social app strips it. A pixel-level watermark is much harder to shake off, and choosing a system others already use means one detector can check images from many sources instead of every company building its own.

The trade-off is control. Neither Apple's document nor the coverage we read mentions a setting to turn the watermark off, so if you use these tools, the tag comes with them. Apple describes the watermark's purpose only as helping identify that an image was created or modified with AI, and it doesn't say anything else is embedded. Still, it's a change to your own photos that Apple announced in a support page rather than on the edit screen. A short notice the first time you use Clean Up after updating would have gone a long way. How AI touches personal data is already a live issue on iOS 27, as [Signal walling off Siri AI](/articles/signal-block-siri-ai-screenshots-iphone-82ce2ead/) showed, and this change deserves the same openness.

## The bottom line

On iOS 27.2 and later, anything you make with Image Playground or Image Wand, and any real photo you change with Extend or Spatial Reframing, carries an invisible "AI was here" mark. Clean Up edits may too, especially bigger ones. Your pictures look exactly the same. If proving a photo is untouched ever matters to you, keep the original and skip the AI tools on that shot.
