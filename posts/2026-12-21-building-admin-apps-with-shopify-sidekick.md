---
title: "Building Shopify Admin apps with Sidekick: what it can build, where it stops, and the catch teams miss"
slug: building-admin-apps-with-shopify-sidekick
description: "Can Shopify Sidekick build custom admin apps for your store? What Sidekick app generation can access, the single-editor rule that catches teams out, and how to use it safely."
date: 2026-12-21
tags: [shopify-plus, sidekick, shopify-apps, shopify-admin, ai]
draft: false
---

Short answer: can you build custom Shopify Admin apps with Sidekick, and should you? Yes, on Basic, Grow, Advanced and Shopify Plus plans, Sidekick can generate internal admin apps from a plain description and install them straight into your store. They can read and change data through the Admin API, including orders, products, customers, discounts, content and analytics. They cannot touch your storefront theme, checkout, Shopify Functions or customer accounts. They are useful for small internal tools you would otherwise run in a spreadsheet, as long as you plan around one rule that catches teams off guard: only the staff member who generated the app can edit it in Sidekick later.

Last week I wrote [a practical guide to using Sidekick in your admin](/blog/shopify-sidekick-admin-assistant/). This post covers the next step: generating small internal apps with it, and knowing where to draw the line between a Sidekick app and a proper custom build.

## What can a Sidekick-generated app actually do?

Sidekick builds apps that live inside your Shopify admin and talk to the Admin API. In practice, that covers six areas of store data:

- **Orders**
- **Products**
- **Customers**
- **Discounts**
- **Content** (metaobjects, files, menus and blog posts)
- **Analytics**

You start from a desktop web browser (app generation is not available in the Shopify mobile app or a mobile browser). Open Sidekick, pick **Generate an app** or type `@app`, turn on Generate app mode, and describe what you want. Sidekick writes a plan, builds the app, and opens an app editor beside the chat.

Inside that editor you can refine the app through chat, click a specific part of the UI to change it, preview different screen sizes, restore an earlier version, or switch to the code view to read and edit the code yourself. When you click **Install**, the app appears on your store's Apps page like any other app, with permissions you can inspect and an uninstall button.

Good examples are small, repeatable admin jobs:

- A reorder helper that looks at recent sales velocity and flags SKUs running low.
- A tool that generates discounted checkout links and QR codes for a shortlist of products before a campaign or pop-up.
- A quick lookup screen that finds a customer and creates a one-off discount without clicking through five admin pages.
- A lightweight internal tracker for merchandising tasks or seasonal launches.

All of those sit inside the admin, read or write Admin API records, and save a team real minutes every week without adding another monthly SaaS subscription. A shopper-facing widget is a different job. The check before another app goes in for that is [Shopify app bloat](/blog/shopify-app-bloat-build-it-yourself-with-ai/).

## What can Sidekick apps not do?

The boundary is clean and worth remembering before you spend an afternoon prompting:

- **No storefront or theme access.** A Sidekick app is never visible to customers and cannot touch your theme code.
- **No checkout or Functions.** It cannot build checkout UI extensions, Shopify Functions, or custom shipping and discount logic that runs inside checkout.
- **No customer account extensions.** If you want to surface data in the customer account area, that is still a standard Shopify app extension.
- **No external systems.** It works with your store's Admin API, not your ERP, warehouse or bespoke middleware.

If the job touches the buyer's browser, checkout, or an external system, skip Sidekick app generation and build it properly.

## The catches teams miss before they install one

Three operational rules sit in Shopify's documentation and matter more than the prompting itself.

### 1. Only the creator can edit the app in Sidekick

An installed Sidekick app is shared at the store level: any staff member whose role allows access to all apps (or to that specific app) can open and use it.

Editing is different. **Only the staff member who originally generated the app can edit it with Sidekick.** Nobody else sees the "Edit with Sidekick" option, not even the store owner or other staff with the Build and manage apps permission.

Think about what happens if a contractor, an agency developer, or an ecommerce manager who later leaves the company generates a tool your operations team relies on every morning. The app still runs, and anyone with app access can use it, until the first time you need a change. Then you are rebuilding it from scratch under another account.

If an app is meant to stick around, generate it under a long-term internal owner, or treat it as a disposable prototype that a developer turns into a version-controlled custom app once it proves useful.

### 2. It can change live, customer-facing store data

Even though customers cannot see the app's interface, it uses the Admin API. A bug in a bulk price, product, metaobject or discount tool writes straight to live store data.

Read the permissions before you install, test the app on a small set of test products or draft records first, and do not give an unreviewed generated app write access to catalog pricing or active discounts.

### 3. Usage limits are shared across the whole store

Sidekick app generation has two rolling limits based on your Shopify plan: an hourly limit and a weekly limit. Both are shared by everyone on the store, and both measure the amount of work Sidekick does rather than the number of apps.

Complex apps and long chains of refinements burn through the weekly allowance faster than people expect. Activity drops off on a rolling window (after an hour for the hourly limit, after seven days for the weekly limit). A generation that has already started will finish if you hit the limit mid-run, but nobody on the store can start the next one until space frees up.

Keep the first prompt specific so you spend fewer refinement rounds.

## Permissions: who should be able to build them?

To generate or edit apps with Sidekick, a staff member needs the **Build and manage apps** organization permission, which is part of the **App developer** role. That role does not grant store access on its own, so it has to be assigned alongside their regular store role.

Keep that permission tight. Most of the team should be able to use an installed internal app, not spin up half-finished apps that touch live Admin API data. Pick one or two people who understand your catalog, your ERP syncs, and what happens when a field gets overwritten.

## How I decide: Sidekick app or real custom app?

My rule of thumb is simple:

- **Use Sidekick** when the tool is internal-only, read-heavy or low-risk to write, has one clear owner, and would take a developer half a day just to wire up the scaffolding.
- **Use Sidekick as a prototype** when your team is not sure what the screen should look like yet. Build a quick version in Sidekick, use it for two weeks, learn what is missing, then hand the real spec to a developer.
- **Build a proper custom app** when the tool needs Git history, code review, automated tests, external APIs, multi-person maintenance, or touches orders, pricing and inventory at scale.

## Questions I get about this

### Which Shopify plans include Sidekick app generation?

Basic, Grow, Advanced and Shopify Plus.

### Can a Sidekick-generated app break my theme or checkout?

Not directly, because Sidekick apps cannot access themes, checkout or Shopify Functions. They can still break what shoppers see if the app edits live products, collections, metaobjects or discounts through the Admin API.

### Can I inspect or edit the code Sidekick writes?

Yes. The app editor lets you switch between the live preview and the code view to read and edit the code directly, and it keeps versions so you can restore an earlier state.

### What happens if the person who built the app leaves?

Other staff with permission can keep using the installed app, and an admin can uninstall it, but nobody else can edit it with Sidekick. Plan ownership before a Sidekick app becomes part of daily operations.

### Does building an app in Sidekick replace a custom app?

For small internal utilities, often yes. For anything customer-facing, integrated with an ERP or warehouse, or maintained by more than one person over time, treat Sidekick as the prototype and build the production version in code.

If you want to decide which internal tools belong in Sidekick and which ones need a proper custom app, I'm happy to look through your setup with you.
