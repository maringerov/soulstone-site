---
title: "Shopify app bloat: when AI makes building it yourself the better choice"
slug: shopify-app-bloat-build-it-yourself-with-ai
description: "Before you install another Shopify app, check if a native feature, a few lines of theme code or a small AI-built tool does the job. A real free gift popup example and a checklist."
date: 2026-12-28
tags: [shopify-plus, apps, ai, theme-development, performance]
draft: false
---

Short answer: how do I stop adding another Shopify app for every new feature, and can AI help me build it myself instead? Often, yes. Before you install an app, check three things in order: whether Shopify already does it natively, whether it is a small piece of theme code, and whether it is an internal tool your team could build with Sidekick. AI coding tools have made the second and third options much cheaper than they were two years ago. Keep the app when it runs real infrastructure you don't want to own, like reviews, subscriptions or a loyalty programme.

I wrote about [the hidden cost of Shopify Plus app sprawl](/blog/hidden-cost-shopify-plus-app-sprawl/) earlier this year. That post is the why. This one is the how: the questions I ask before an app goes in, and a recent example where an app came out.

## Why does app bloat keep happening?

Because installing is easier than deciding. An app is one click and a free trial. Writing the feature used to mean a developer ticket, a quote and a few weeks of waiting. So teams picked the app, and each one added a script, a fee and one more thing that can break during a campaign.

That trade has changed. A popup, a badge, a size note or a cart message is now a short job with an AI coding tool and a developer who reviews the result. The cost moved from writing the code to owning it, and for small features, owning it is cheap.

## The questions I ask before any new app

1. Does Shopify do this natively now? Automatic discounts, bundles, metafields, metaobjects, markets and customer account pages cover a lot that needed an app a few years ago. Check the admin and the changelog first.
2. Is it a display problem or a logic problem? If it only changes what the shopper sees, it belongs in the theme. A few hundred lines of Liquid and JavaScript, with settings in the theme editor, beats a third-party script on every page.
3. Is it for the team, not the shopper? Internal reports, bulk edits and checklists can be a small admin app. I covered what [Sidekick can build for the admin](/blog/building-admin-apps-with-shopify-sidekick/) and where it stops.
4. Does it need rules at checkout? Then it is a discount or a Function, not a storefront widget. Native automatic discounts first, a [Discount Function](/blog/shopify-functions-automatic-discounts/) when the admin can't express the rule.
5. Does it run a service? Reviews with moderation, subscriptions with billing, loyalty with a points ledger. Keep the app. You don't want to rebuild and host that yourself.

If the answer to 1 or 2 is yes, I don't install anything.

## A real example: a free gift popup that didn't need an app

This month I moved a free gift offer for a premium home and body care brand out of a cart app and into the theme. Buy a refill, get a free set of fragrance sticks, and pick the size in a popup.

When I looked at how it worked, the app wasn't doing the important part. The price of zero came from a native Shopify automatic discount that was already set up. The app only showed the popup and added the line to the cart. The theme even had its own gift popup built in, switched off because its product list pointed at old products. So the app was a display layer on top of logic Shopify already ran.

The new version is native theme code. The popup opens when a tagged refill is added, from the product page, the quick add on collection cards and the cart drawer. The team picks the gift products and edits the copy in the theme editor, in every language. One script and one widget fewer on every page.

Most of the code was written with an AI coding agent. What took my time was the part AI doesn't do for you: finding where the price really came from, deciding which files to touch, and testing it in a real cart before and after.

## What I'd check before you switch off the app

- Switch the app widget off the same day. The new popup went live, and the old app widget kept running until someone set it offline in the app's own admin. For a short window, both could fire. Put the app switch-off on the go-live checklist, with a name next to it.
- Test a real add to cart on the live store. Not only the preview. Add the product, check the popup, check the free line at zero, and check that the old flyout is gone.
- Watch quantity changes in the cart. Changing a quantity in the drawer can behave differently from the first add, because discount allocation is Shopify's job, not the theme's. Test it and write down what you see.
- Uninstall once you're sure. A disabled app can still load scripts or keep access to your data. When the new version has run cleanly through a sale, remove the app.

## Building it yourself isn't free either

A custom feature still needs an owner. Earlier this year I reviewed a custom app where a vendor API key could be read in the browser by any logged-in shopper, privacy webhooks were missing, and the packages had dozens of known vulnerabilities. Nobody decided to build it badly. It was built fast and then left alone.

So my rule is simple. Theme code and small admin tools, yes, built with AI and reviewed by someone who knows the store. Anything that holds customer data, talks to another system with a secret key, or runs during checkout gets a proper custom app or stays with a vendor who maintains it.

## Questions I get about this

### Can AI build a Shopify app for me?

For internal admin tools, Sidekick can generate a small app inside the admin. For theme features, AI coding tools write good Liquid and JavaScript when someone gives them the right files and checks the result. For anything with customer data or checkout logic, use AI to write faster, not to skip review.

### Will removing apps make my store faster?

Usually, if the app loads scripts on every page. Measure before and after on mobile. Removing a widget that only loads in the cart changes less than removing one that loads site-wide.

### What should I never build myself?

Reviews, subscriptions with billing and loyalty points ledgers. They need hosting, moderation, payments or compliance work that a good app already does.

### How do I find which apps I can replace?

List every app with what it does, what it costs and where it shows up. Then run each one through the questions above. In most stores I look at, at least one turns out to be a display layer on top of something Shopify already does.

If you'd like a second pair of eyes on your app list before the next campaign, I'm happy to go through it with you.
