---
title: "Shopify API version 2026-01 ends on 16 January 2027: what happens to your Functions, and how to upgrade in time"
slug: shopify-api-version-2026-01-functions
description: "What happens to Shopify Functions pinned to API version 2026-01 after 16 January 2027? They keep running on a newer schema nobody tested. How to find them, upgrade them and test checkout."
date: 2026-12-17
tags: [shopify-plus, shopify-functions, api-versions, checkout, custom-apps]
draft: false
---

Short answer: what happens to my Shopify Functions when API version 2026-01 stops being supported on 16 January 2027? Nothing you will see, and that is the problem. Shopify doesn't switch them off. It runs them on the oldest version that is still supported, 2026-04, with an input schema you never tested. Your discounts, delivery rules and free gifts keep running, possibly on different data. Find every Function on 2026-01 now, move it to 2026-10, regenerate its schema and test a real checkout before the middle of January.

## How do Shopify API versions work?

Shopify releases a new API version every quarter, in January, April, July and October. Each stable version is supported for at least 12 months. Function APIs follow the same calendar as the Admin API and webhooks.

When a version is retired, requests that still target it don't fail. Shopify falls forward and answers with the oldest version that is still supported. For the Admin API you can see this in a response header. A Function has no response that anyone reads. It runs inside checkout, and nobody watches it.

The dates that matter now:

- 2026-01 is supported until 16 January 2027.
- After that, 2026-04 is the oldest supported version, until April 2027.
- 2026-10 is the latest stable version, supported until October 2027.
- 2027-01 is a release candidate and becomes stable in early January.

## Why is a fall-forward worse for Functions than for the Admin API?

There are three reasons I see in practice.

A Function reads its input through a GraphQL query written against one schema. If a field changed between versions, the function gets data in a shape its code doesn't expect. Checkout doesn't crash. The discount just doesn't apply, or lands on the wrong line.

Functions also run where problems are hard to spot: discounts, delivery options, cart transforms and validation. When one quietly stops doing its job, the first signal is often a customer email about a missing free gift.

And Shopify CLI won't deploy an app that targets a version older than 12 months. So the day you need a quick fix after 16 January, you first have to do the upgrade you skipped, under pressure.

I wrote about [how a Discount Function works](/blog/shopify-functions-automatic-discounts/) last week. This post is about keeping the ones you already have running.

## What did I find in a real client app?

Earlier this month I checked the custom app of a premium brand I work with, as part of my weekly pass of Shopify's changelog against client code. Four Functions were still pinned to 2026-01: a delivery customization, a free delivery discount, and two that run a gift with purchase together, a cart transform and its discount. The other extensions in the same app were on 2026-04 and 2026-07, so they are fine until April and July 2027.

The same check found a second issue that a version bump alone won't fix. Since early December, a cart can hold more than one delivery group, including a pickup group, on every API version. The free delivery discount applied itself to the first group in the list. With shipping and pickup in one cart, that first group can be the pickup group, and free shipping misses the parcel. That fix belongs in the same release, because the test is the same checkout.

## How do I find which Functions are on 2026-01?

Every Function has a shopify.extension.toml file with an api_version line. In the app's code:

1. Search every shopify.extension.toml for api_version.
2. List each extension with its type and version. Check the app's root config too, because an extension without its own value uses the root one.
3. Mark everything on 2026-01, or older, as urgent.
4. Note the apps you didn't build. For an app from the Shopify App Store, the developer owns the upgrade, so ask them for their date.

If nobody has the code for a custom app, that is the real finding. Get it back before January.

## How do I upgrade a Function to a new API version?

The steps are short. The testing is the work.

1. Set api_version = "2026-10" in the Function's shopify.extension.toml.
2. Run shopify app function schema to regenerate schema.graphql for that version.
3. For JavaScript Functions, run shopify app function typegen to regenerate the types from your input query.
4. Read the changelog for that Function API between your old and new version, and check each field your input query uses.
5. Build, deploy to a development store and test there.
6. Release the new app version to the live store and test again.

I go to 2026-10, not 2026-04. 2026-04 only buys three months. 2026-10 covers most of next year and matches what new code should use anyway.

## What should I test before 16 January?

Test the checkout, not only the code. For a typical set of Functions:

- Each discount with a cart that qualifies and one that just misses.
- Discounts combined with each other and with a code, the way your combinations are set.
- Free gifts added, removed, and priced at zero in cart and checkout.
- Delivery options with shipping only, pickup only, and both in one cart.
- Shop Pay and the express buttons, which skip the cart page.
- Each market and currency you sell in.

Write the results down with screenshots. If something breaks after 16 January, you want to know whether it worked before.

## When should we do this, with the holidays in between?

Now. Mid December to mid January has a lot of days off, and January sales run in the same weeks. I'd do the version bump and the development store test before Christmas, and release to the live store in the first week of January, outside a sale window.

## Questions I get about this

### Will my Functions stop working on 16 January 2027?

No. They keep running, on 2026-04. They can behave differently if a field they read changed between versions.

### Do I need to do anything for apps from the Shopify App Store?

The app developer upgrades those. Ask them, and test your checkout after their update anyway.

### Can I just move to 2026-04?

You can, but you'll do the same job again in April. Move to 2026-10.

### Does this affect my theme?

No. Liquid themes aren't versioned this way. It affects custom apps: Functions, Admin API calls, webhooks and UI extensions.

### What about Shopify Flow?

Flow runs on a version Shopify manages. After each Flow upgrade, check your workflows for "Update required".

If you'd like a second pair of eyes on your app's Functions before 16 January, I'm happy to look at them with you.
