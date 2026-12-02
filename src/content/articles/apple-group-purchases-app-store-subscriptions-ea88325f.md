---
title: "Apple Just Documented Group App Subscriptions. The Buyer Pays for Empty Seats."
description: "StoreKit docs let one person buy an App Store subscription for up to 100 people. The buyer pays for every seat, used or not. Apps must adopt it, and Apple has not set a public launch date."
pubDate: 2026-12-02T16:07:31.000Z
draft: false
author: "Inside Cupertino"
tags:
  - app-store
  - subscriptions
  - group-purchases
  - storekit
  - ios-27-3
  - family-sharing
source:
  name: "Apple Developer"
  url: "https://developer.apple.com/documentation/storekit/supporting-multiseat-purchases-in-your-app"
heroImage: "https://images.unsplash.com/photo-1522202176988-66273c2fd55f?w=1600&q=80&auto=format&fit=crop"
heroAlt: "Three people sit around a wooden table with two open laptops, a closed brown notebook, and two glasses, talking and laughing"
---

On December 1, Apple published StoreKit documentation for a feature it first showed at [WWDC earlier this year](https://developer.apple.com/videos/play/wwdc2026/391/): Group Purchases. One person, whom Apple calls the group purchaser, can buy an auto-renewable App Store subscription for a group of up to 100 people, including themselves, and invite the rest. The same pages also cover volume purchasing, which lets a business or school buy seats through Apple Business Manager or Apple School Manager with no maximum group size, then assign them through a device management service.

[MacRumors](https://www.macrumors.com/2026/12/01/ios-27-3-subscriptions-for-groups/) and [9to5Mac](https://9to5mac.com/2026/12/01/apple-prepares-to-expand-app-store-subscriptions-to-groups-and-organizations/) spotted the new pages. The primary source is Apple's own [Supporting multiseat purchases in your app](https://developer.apple.com/documentation/storekit/supporting-multiseat-purchases-in-your-app) documentation.

This is for people who already split an app with a run club, a coaching group, a small team, or friends who are not in the same Family Sharing group. It is not a switch you can flip today in Settings. It only appears in apps that turn it on, and Apple has not given a public date for when customers will start seeing it. What we can do now is read the rules Apple just gave developers.

## How a group purchase works

The buyer chooses how many seats to get when they subscribe. They pay for every seat, whether or not someone is using it. The people they invite are never billed. The buyer always holds the first seat, so their own access lasts as long as the subscription does. Every seat renews together, on the same date each billing period.

Developers can charge the regular per-person subscription price for every seat, which is the default, or set volume-discount pricing across up to five tiers. In Apple's model, each tier is cheaper per seat than the one before it, and seats fill the most expensive tier first.

This is different from Family Sharing. If a subscription already supports Family Sharing and the developer also allows group purchases, only the buyer can share their own access with family members. Every other seat is for one person. Volume purchases through Apple Business Manager or Apple School Manager do not support Family Sharing at all.

## The catches that will matter in practice

Empty seats are not free. If you buy 10 seats and only six friends join, you are still paying for 10 until you shrink the group.

You can add seats at any time, in the app or in subscription settings. Apple charges a prorated amount for the rest of the current period, and the group renews at the new size on the existing renewal date. Reducing the number of seats is slower. Only the buyer can do it, only in their subscription settings, and the change takes effect at the next renewal. The app itself cannot cut the seat count for you. That is in Apple's [life-cycle documentation](https://developer.apple.com/documentation/storekit/managing-the-life-cycle-of-multiseat-subscriptions).

Removing a member is not the same as shrinking the bill. Take someone out, and their seat becomes available for someone else. The group size, and what you pay, stays the same until you reduce it for the next renewal. Invited members can leave on their own at any time, which also frees a seat without changing the price.

The other catch is geography, and it will hit anyone whose friends keep Apple Accounts in different countries. When Apple handles the invitations, every invited member needs an Apple Account in the buyer's App Store storefront — the same country or region as the person paying. They also have to accept the invite on an Apple device. A Canadian buyer whose friends use U.S. App Store accounts would not be able to add those friends under Apple-hosted invitations.

Developers can run their own invitation system instead. In that case, Apple's docs say invited members "can accept invitations on any platform and from any storefront." The app still has to enforce its own content-rights or regional limits, if it has any, before it grants access. You will not know which model an app uses until that app turns the feature on.

## When you will actually see it

The new APIs that handle seat-based pricing, multiseat transaction details, and the invitation and consent sheets require iOS 27.3, iPadOS 27.3, or macOS 27.3. The basic purchase options that buy seats are available back to iOS 15, iPadOS 15, and macOS 12. Apple says customers can buy group subscriptions in an app on iOS, iPadOS, and macOS.

None of that is a ship date for you. Apple has not announced when Group Purchases will be available to the public, and it has not named any apps that will support it. MacRumors and 9to5Mac both treat the December 1 documentation as the next step after the WWDC preview, not as a consumer launch. Until an app you already pay for — or want to split — adopts it, there is nothing to buy.

For organizations, volume purchasing is the other path: an administrator buys seats in Apple Business Manager or Apple School Manager, with no maximum group size, and assigns them through a device management service. The people who receive a seat do not pay.

If you have been waiting for a way to split an app with people who are not in your Family Sharing group, this is the mechanism. Just go in knowing the buyer covers empty chairs, a Canada-and-U.S. friend group will not work under Apple-hosted invites, and a smaller group only gets cheaper at the next renewal.
