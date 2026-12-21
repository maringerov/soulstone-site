---
title: "Automatic discounts with custom rules on Shopify: when you need a Discount Function, and how I build one"
slug: shopify-functions-automatic-discounts
description: "Can a Shopify automatic discount follow your own rules, like members only or tiered by spend? Use the native discounts first, then a Discount Function. How it works, and what to check."
date: 2026-12-10
tags: [shopify-plus, shopify-functions, discounts, checkout, custom-apps]
draft: false
---

Short answer: how do you make a Shopify automatic discount follow your own rules, like members only, tiered by spend, or limited to one collection over one weekend? First check whether a native automatic discount already does it, because most of the time it does. When it doesn't, write a Discount Function: a small piece of code that Shopify runs inside its own checkout, attached to an automatic discount that the team still sees and manages in the Discounts page. On any plan you can get Functions through an app from the Shopify App Store. A custom app with your own Functions needs Shopify Plus.

## What can the native automatic discounts already do?

More than people expect. Before I write any code I go through what the admin offers:

- Amount off products, amount off order, Buy X get Y and free shipping, all available as automatic discounts.
- Minimum purchase amount or minimum quantity.
- Specific products or collections.
- Eligibility by customer segment, which covers a lot of "members only" requests.
- Start and end dates in the store's time zone.
- Combination settings per discount.

If the rule fits in those boxes, use them. No code means nothing to maintain and nothing to upgrade.

## When do I reach for a Discount Function?

When the rule has a condition the admin can't express, or when several conditions have to be true at once. The cases I see most:

1. The percentage steps up with what the customer spends on certain products, not on the whole cart.
2. The discount depends on a tag, a cart line property or a metafield, such as an engraving on a ring or a loyalty tier.
3. One discount gives product, order and shipping savings together.
4. The team wants an on and off switch that is not the discount's own start date.

If you only need one of these once, an app from the App Store may already do it. If the rule is yours and you will run it every season, a Function in your own app is usually cleaner. I wrote about the cost of adding apps for every small need in [the hidden cost of app sprawl](/blog/hidden-cost-shopify-plus-app-sprawl/).

## How does a Discount Function work?

The current Discount Function API handles one discount per function, code or automatic, and that discount can save on three classes: product, order and shipping. You pick the classes when you create the discount. The function only returns savings for the classes that discount has.

There are two places it runs. One target handles cart lines and the order subtotal. A second target handles shipping rates. Shopify sends your function the cart data you ask for in a GraphQL input query, your code decides, and it returns a list of discount operations. No server of yours sits in the checkout. The code runs on Shopify, compiled to WebAssembly.

A few limits from Shopify's docs that shape the design:

- A store can have up to 25 discount functions active. They all run at the same time and know nothing about each other.
- The input query has a cost budget of 30. A metafield costs 3, a customer tag check costs 3 and a collection check costs 3. It fills up faster than you think.
- The function has an instruction budget, 11 million instructions for carts up to 200 lines. Shopify recommends Rust for speed. JavaScript works for simple rules.

## What does a real one look like?

This autumn I built a members' sale weekend for a brand I work with. The rule:

- Only customers with a loyalty tier tag qualify.
- Only items from one sale collection count.
- The percentage steps up twice as the spend on those items passes two thresholds.
- It only runs between a start and end time in the store's own clock.
- A shop metafield works as the on and off switch, so the team can stop it without touching the discount.

The input query asks for exactly that: the customer's tags, each line's subtotal and whether the line is in the collection, the shop metafield and the local time. Here is the shape of the logic, simplified and with example numbers:

```js
export function cartLinesDiscountsGenerateRun(input) {
  if (!input.discount.discountClasses.includes("PRODUCT")) return { operations: [] };
  if (input.shop.saleActive?.value !== "true") return { operations: [] };
  if (!input.cart.buyerIdentity?.customer?.isMember) return { operations: [] };

  const lines = input.cart.lines.filter((l) => l.merchandise.inSaleCollection);
  const spend = lines.reduce((sum, l) => sum + Number(l.cost.subtotalAmount.amount), 0);
  if (lines.length === 0) return { operations: [] };

  const percentage = spend >= 150 ? 20 : spend >= 100 ? 15 : 10;

  return {
    operations: [{
      productDiscountsAdd: {
        candidates: [{
          message: `Members sale ${percentage}% off`,
          targets: lines.map((l) => ({ cartLine: { id: l.id } })),
          value: { percentage: { value: percentage } },
        }],
        selectionStrategy: "FIRST",
      },
    }],
  };
}
```

The rules sat in their own small file with tests for every threshold, the window edges and a non-member cart. That test file is worth more than the function.

What I would change next time: the collection and the dates were written into the input query. That is fine for one weekend, but changing them means a deploy. For a rule the team runs every season, I put the settings in the discount's own config metafield.

## Where should the settings live?

In a metafield on the discount. Shopify's pattern is a JSON metafield in your app's namespace, declared in the app config, which the function reads in its input query. A small settings screen in the admin lets the team change it without a developer.

Two things I learned the hard way on another store:

- **Validate what gets saved.** On a gift with purchase setup, the tier settings were saved as JSON from an admin page without a check, and the checkout logic trusted them. Only staff could reach that page, but a typo could still break pricing in checkout. Check the numbers, the order of the tiers and the product IDs before you save.
- **Keep one source of truth.** If the theme shows a progress bar and the function applies the saving, both must read the same settings. I covered that problem in [campaign merchandising flows](/blog/shopify-campaign-merchandising-flows/), and the gift side in [how to add gift with purchase in Shopify](/blog/shopify-gift-with-purchase-setup/).

## How does it combine with my other discounts?

The same way any other discount does. Each discount has its own combination settings for product, order and shipping discounts, and two discounts only stack when both allow it. Only one shipping discount can apply per order. Stacking more than one product discount on the same line item needs Plus.

This is where most surprises come from. On one store this autumn, the welcome codes combined with product discounts but not with order or shipping discounts. The team wanted them to stack with everything. The fix was simple, but it had to be done on each code, across dozens of batches. Before any bulk change to discounts, export the current settings first, so you can put them back if the change hits the wrong ones. We needed that backup once.

## What should I test before it goes live?

My short list:

1. A cart that qualifies, a cart just below each threshold and a cart just above.
2. A customer who is not eligible, and a guest.
3. The discount next to your other live automatic discounts and a typical code.
4. Shop Pay and the express buttons, which skip the cart page.
5. The start and end time, tested with the clock moved, in the store's time zone.
6. The switch off, and the discount ends.

Then keep the function's API version current. When a version is retired, Shopify runs the function on the oldest supported version, a schema you never tested. The 2026-01 cutoff and the upgrade steps are in [Shopify API version 2026-01](/blog/shopify-api-version-2026-01-functions/).

## Questions I get about this

### Do I need Shopify Plus for custom discounts?

For your own custom app with Functions, yes. On any plan you can install an app from the Shopify App Store that uses Functions.

### Can a Discount Function add a free gift to the cart?

No. A discount changes prices, never what is in the cart. Adding the gift is a job for the theme, an app or a checkout extension, and the discount makes it free.

### Will customers see the discount in the cart and checkout?

Yes. It shows like any automatic discount, with the message your function returns, in the cart, checkout and POS.

### Does it work on subscriptions and draft orders?

Partly. On recurring subscription orders the function does not run again. Draft orders are supported, except for functions that call an external service.

### Can the function call my own server?

Only in limited cases. Network access is for custom apps on enterprise stores, on request. Most rules don't need it. Put the data in a metafield instead.

If you want a second pair of eyes on a discount rule before you build it, I'm happy to look at it with you.
