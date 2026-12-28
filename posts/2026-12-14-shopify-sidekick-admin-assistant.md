---
title: "What can Shopify Sidekick do in your admin? A practical guide for ecommerce teams"
slug: shopify-sidekick-admin-assistant
description: "Is Shopify Sidekick worth using, and what is it safe to hand over? What the AI assistant in the admin does well, where it needs a human check, and how I roll it out with a team."
date: 2026-12-14
tags: [shopify-plus, sidekick, ai, shopify-admin, ecommerce-teams]
draft: false
---

Short answer: what can Shopify Sidekick do for my store, and is it safe to let the team use it? Sidekick is the AI assistant built into the Shopify admin. It answers questions with your own store data, drafts changes to products, collections, discounts and more, and builds Flow automations from a plain description. Nothing goes live until someone reviews and publishes it. Start with reporting and finding gaps in your data, add reviewed bulk edits next, and keep your live theme out of its reach if a developer manages that theme in code.

## What is Sidekick, in plain terms?

It is a chat panel that sits on every page of the Shopify admin, on desktop and in the Shopify app, by text or voice. It works with the permissions of the staff member who uses it. It cannot see more than that person can, so your staff roles are still the main control.

For longer tasks it plans the steps and keeps working in the background, even if you close the chat. It can also write and run its own code to forecast or compare numbers, and search the web with its sources cited.

## What is it good at today?

This autumn a brand I work with asked me to scope how their ecommerce team should use it. I went through Shopify's documentation feature by feature. Ordered by value against risk, this is where I landed:

1. **Reporting questions.** Sidekick writes ShopifyQL, builds charts and links to the report. "Sales by market for last week compared with the same week last year, as a table" takes seconds instead of a custom report. The more exactly you name the metric and the columns, the better the answer.
2. **Finding gaps.** Products with no image alt text, no barcode, no product type or missing translations. This is where it saves the most dull work.
3. **Reviewed bulk edits.** Tags, metafields, collections and SEO titles come back as a set of draft store changes you review and publish together.
4. **Drafts of discounts and segments.** Useful as a first pass that someone compares with the brief.
5. **First drafts of content.** Product descriptions and meta descriptions, ideally through a saved skill that holds your brand voice.
6. **Flow automations.** Describe the rule, Sidekick builds the workflow, and you switch it on yourself.

When those reporting questions need to sit in Claude or ChatGPT rather than in the admin, that is [connecting Shopify to an AI tool](/blog/connect-shopify-to-ai-tools-store-pulse/).

## How do the reviews work, and what should I watch?

When Sidekick changes your store it collects the drafts in a Store changes card. A few details from Shopify's docs that matter in practice:

- One set holds up to 50 changes. Ask for more and it drafts the first 50, then waits.
- Drafts expire 10 days after the last update to the set.
- Published changes cannot be undone automatically. To reverse one, you ask Sidekick to change the values back and publish again. If the item changed again in between, it may not fully go back.
- If publishing does more than the listed changes, such as clearing a field on every item, a "Check this before you publish" banner says so. Read it.
- Store changes are not available in the Shopify app. Review them on desktop or in a mobile browser.

My rule for teams: open a few examples before you publish a set, and have a second person check anything that touches prices or discounts.

## What should I keep it away from?

**The live theme, if a developer manages it in code.** In the theme editor Sidekick can change settings and add, move or hide sections and blocks your theme already has. That is handy for a small store. On a store where the theme lives in a Git repo and releases go through review, an edit made in the live theme editor changes the same files the next release writes. One side overwrites the other. I covered why that matters in [single theme vs multi theme releases](/blog/shopify-single-theme-vs-multi-theme-releases/). If the team wants to try a layout idea with Sidekick, do it on a duplicate theme and hand the result to the developer.

**Canvas on a multi-market store, for now.** Canvas lets Sidekick redesign whole templates, but a Canvas theme stops receiving theme updates, and at launch it did not support Markets, translations or app blocks.

**Checkout.** In the checkout editor Sidekick explains settings and points you to them. It cannot change the checkout itself.

**Simulated shopper tests as proof.** Sidekick can suggest storefront changes that were tested on AI simulated shoppers. Treat those as ideas. A real test needs real traffic, which I wrote about in [A/B testing on Shopify](/blog/ab-testing-on-shopify/).

## How do skills and memory change things?

A skill is a saved instruction for a task you repeat, such as a weekly sales summary by market. You can save up to 50, and Sidekick picks the right one on its own. Skills only work in conversations with memory on.

Memory is useful and worth understanding. Conversations stay for about 3 months after their last message. Facts Sidekick saves to memory don't expire until it updates them or you ask it to remove them. It can also see your admin activity from about the last 12 hours. For anything sensitive, turn memory off for that conversation, and don't paste customer personal data into the chat.

## What does a good prompt look like?

Specific, with the format you want back and a clear "don't change anything yet". Two I gave that team:

- "Show sales, orders and average order value by market for last week compared with the same week last year, as a table."
- "List active products with no barcode, no product type or no image alt text."

Last week I wrote a longer one for the same team: a weekly conversion check. It asks Sidekick to look at the funnel from sessions to orders by device and market, find the single biggest drop, rule out low volume, bot traffic, promotions, stock and tracking gaps, then give three options using only sections the theme already has, with one marked as recommended. It ends with "Don't change anything in the store." The team decides and makes the change. That last line is the one I would put in most prompts while a team is still learning the tool.

## How would I roll it out?

1. **Week one and two: read only.** Two or three people, their current permissions, reporting and gap finding. Nothing published.
2. **Then reviewed changes.** Collections, tags, metafields and SEO meta in sets of 50 or fewer. Content drafts through a brand voice skill, with a claims check if you sell cosmetics or supplements.
3. **Then Flow.** Each workflow is reviewed by someone who knows your integrations before it is switched on.
4. **Theme work stays with the developer.** Write that rule down so nobody has to guess.

## Questions I get about this

### Is Sidekick free?

It is included in the Shopify admin. Shopify says features and usage limits vary by plan, and image generation has a monthly limit shared by the whole store.

### Can Sidekick see data my staff can't?

No. It uses the permissions of the person chatting with it.

### Can I undo a change Sidekick published?

Not automatically. Ask it to set the values back and publish that as a new change. That is why the review step matters.

### Will Sidekick replace my developer?

For admin work, it takes over a lot of small tasks, which is good. Theme architecture, custom apps, Functions and checkout extensions still need someone who owns the code. Sidekick can also generate simple admin apps now. That is [the next post](/blog/building-admin-apps-with-shopify-sidekick/).

### Is it safe to use for discounts?

As a draft, yes. Check dates, combinations and markets before you publish, and have a second person look at anything with a price on it.

If you want help setting Sidekick up for your team, with skills and rules that fit how you work, I'm happy to look at it with you.
