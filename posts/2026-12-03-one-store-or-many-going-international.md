---
title: "One Shopify store with Markets, or a store per country? How to decide when you go international"
slug: one-store-or-many-going-international
description: "Should you sell abroad from one Shopify store with Markets or open a separate store per country? The default I use, what separate stores really cost, and the few cases where they are worth it."
date: 2026-12-03
tags: [shopify-plus, international, markets, store-architecture, premium-brands]
draft: false
---

Short answer: should you run one Shopify store with Markets, or open a separate store for each country? Start with one store and Markets. You get one catalog, one stock count, one set of customers and one theme to look after, with local currency, domains and languages per market. Open a separate store only when a country needs different products, its own legal entity, or its own team running it day to day. Everything else is cheaper to do inside one store.

## What the two options are

**One store with Markets.** One Shopify store sells to many countries. Each market can have its own currency, domain or subfolder, language, catalog and pricing. Behind it there is one admin, one product list, one inventory and one order history.

**Expansion stores.** On Shopify Plus, an expansion store is an additional store under the same organization and contract. It has its own settings, theme, apps and storefront. Shopify's own examples include an international store with the same brand and products in another language, region or currency.

Both are valid. They solve different problems, and picking the wrong one is expensive to undo.

## Why I start with one store

Most of the premium brands I work with sell the same products to every country. For them, a second store means doing everything twice.

- **Catalog.** Every product change, new launch and price update happens in each store, or through a sync you have to build and watch.
- **Inventory.** Stock lives per store. If two stores sell from one warehouse, you need something to keep the numbers true.
- **Theme and apps.** Each store has its own theme and its own app installs, and many apps bill per store. I wrote about the release side in [single theme vs multi-theme releases](/blog/shopify-single-theme-vs-multi-theme-releases/) and about the cost side in [app sprawl](/blog/hidden-cost-shopify-plus-app-sprawl/). Both get worse with every store you add.
- **Customers and reporting.** Customers are per store, so a returning buyer in a second country starts from zero. Reporting for the whole brand needs a roll-up.
- **Licences.** Shopify's help pages say each live expansion store needs its own theme licence.

With Markets, a market can have its own currency, domain, language, discounts and duty and tax settings. Per-market theme changes are available on Grow, Advanced and Plus. Checkout blocks and business entities per market are Plus features. You can create as many country or region markets as you need on any plan.

That covers most of what a brand wants from "a store for Germany".

## When separate stores are the right answer

I would look at expansion stores when one of these is true:

1. **The catalog is genuinely different.** A country gets other products, not only other prices or translations.
2. **A local team runs it.** Shopify's own help page says that businesses with globally dispersed teams who manage operations independently may prefer multiple stores. If two teams would otherwise fight over one admin, two stores can be calmer.
3. **The legal or financial setup demands it.** Separate entities, separate payouts or separate tax setups sometimes point to a store each. Markets can now customize business entities on Plus, so check that first with your finance team.
4. **A different business model.** B2B wholesale, or an employee or VIP store, often sits better apart. Shopify pre-approves these as expansion store types.

If none of these is true, the case for a second store is usually "it feels cleaner". It rarely stays clean.

## What Shopify allows, and the limits to know

A Shopify Plus organization can have ten stores on its contract at no extra cost: one main store and nine expansion stores. Staging stores do not count. Beyond ten you contact Shopify Support.

There are conditions. Expansion stores must carry the same brand name and the same kind of goods as the main store, and their billing currency must be USD or INR. The billing currency is separate from the currency you sell in.

These are the rules as Shopify's Help Center states them today. They can change, so confirm them on the [expansion stores page](https://help.shopify.com/en/manual/organization-settings/expansion-stores) before you plan around them.

## What I look at on a real store

On a premium skincare store from the Netherlands that I reviewed this autumn, the structure was already sensible: one Shopify store, one catalog, and three country domains run through Markets. The same products and the same stock sat behind every domain.

The gaps were in the finishing. A fourth country was promised in the brand's own copy, but its domain only redirected to the main site and no market sat behind it. Pound badges showed on euro prices. One country's checkout still showed text in the wrong language.

So the question there was not "one store or many". It was "finish the markets you have, and be honest about the ones you don't". That is a smaller and cheaper job than a second store, and it is the most common situation I find. Translation is a separate question. Structure comes first, then language.

## A simple way to decide

Ask these in order:

1. Do all countries sell the same products? If yes, start with one store and Markets.
2. Does a local team need its own admin, or does a legal setup need its own store? If yes, price out an expansion store and the sync work it needs.
3. Can you name who will keep the catalog, stock and theme in step across stores? If not, don't open the second store yet.

If you are weighing a move, my view on [replatforming](/blog/replatforming-usually-wrong-answer/) applies here too. Restructuring is rarely the fix for a slow quarter. Check what is already set up before you add anything.

## Questions I get about this

### Do I need Shopify Plus to sell in several countries?

No. Country and region markets are available on every plan, with local currencies, domains and languages. Plus adds more control, such as checkout blocks per market, and the option of expansion stores.

### How many stores can I have on Shopify Plus?

Ten on a standard contract: one main store and nine expansion stores, not counting staging stores. More than that needs Shopify Support.

### Can I start with Markets and move to separate stores later?

Yes, but it is real work. Products, customers, orders and theme changes do not move on their own. If a split is likely within a year, plan for it now.

### Is a separate store better for SEO in each country?

Not by default. Markets can use country domains or subfolders, so you can have local addresses in one store. The deciding factors are the content and links you build, not the number of stores.

### Should each country have its own theme?

Rarely. Per-market changes inside one theme cover most needs, and they keep release work to one theme instead of several.

If you would like a second pair of eyes on your international setup before you commit to a structure, I'm happy to walk through it with you.