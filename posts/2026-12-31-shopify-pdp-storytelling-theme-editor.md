---
title: "Storytelling on Shopify product pages: using the theme editor for brand worldbuilding"
slug: shopify-pdp-storytelling-theme-editor
description: "How premium Shopify brands can tell a richer story on every product page with sections, metafields and metaobjects in the theme editor, without a developer for each change or a page builder app."
date: 2026-12-31
tags: [shopify-plus, theme-development, product-page, metafields, cro]
draft: false
---

Short answer: how do I tell my brand story on Shopify product pages without a developer for every change? Build the story into the theme as sections and blocks, keep the words and images that belong to each product in metafields and metaobjects, and connect the two in the theme editor. Then your team writes and rearranges the story itself, product by product, and the page still loads like a normal theme page. Most stores have the tools for this already. What they lack is the structure.

I wrote about [the anatomy of a product page that closes premium buyers](/blog/premium-product-page-anatomy/) earlier this year. That post covers what goes on the page and in which order. This one is about the theme editor side: how to set the page up so the story can grow without breaking.

## Why does brand storytelling stop at the product page?

Because the homepage gets a campaign and the product page gets a template. Premium brands spend real money on photography, scent notes, origin stories and founder words. Then the product page shows a title, a price, a gallery and three accordions with the same generic text on every product.

The story usually exists. It sits in a lookbook, a PDF or the brand team's heads. It doesn't reach the product page because every change there looks like a developer job, so it never gets scheduled.

## Where the story should live in a Shopify theme

I split it into three layers, and each one has its own home.

1. The layout lives in the theme. Sections and blocks decide what a story band looks like: an image with text, a quote, ingredient or material notes, a how to use strip. A developer builds these once, with settings for spacing and colour schemes so they fit the brand.
2. The content lives on the product. Text and images that belong to one product go into product metafields: the scent story, the origin of a material, how to use it, a pull quote from a real review.
3. Shared story pieces live in metaobjects. An ingredient, a material, a maker or a collection chapter is written once and used on every product that needs it. Change it in one place and every page that shows it updates.

The theme editor is where these meet. With dynamic sources you connect a section setting to a metafield, so one product template can show a different story on every product. The team picks the sections, the order and the source. Nobody edits code to change a sentence.

## A real example: one rename, more than thirty templates

This month a premium home and body care brand asked me to rename one accordion on its product pages. A one word change. It touched more than thirty product templates, because over the years each product line got its own template and the title was typed into each one.

Nothing went wrong, but it showed the cost. When the story is typed into templates, every small change becomes a job, and the job gets put off. The fix is not fewer templates for their own sake. It is moving the words out of the templates and into the product, so a template only decides the layout.

The same week I did the opposite for that brand. The how to use content on product pages now reads from a product metafield. Each product carries its own instructions, the team edits them in the product admin, and the section can be linked to directly. One template, as many stories as there are products.

## How I set up a product page for storytelling

- Start with an audit. List every product template and what differs between them. Often it is only text, which belongs in a metafield, not a new template.
- Define the metafields first, in Settings, Custom data, with clear names and descriptions. A field called story_2 helps nobody in a year.
- Use metaobjects for anything shared. Ingredients and materials are the usual ones. Give each entry an image, a short line and a longer text, so the same entry works as a chip, a card or a full band.
- Build a small set of story sections. Five well made sections cover most premium brands. Twenty half finished ones turn the theme editor into a maze.
- Let sections hide themselves when their metafield is empty. Then a product without a founder quote simply doesn't show the quote band, and nobody has to remember to switch it off.
- Keep the buy box clean. The story goes below the first screen, or in the gallery as captions. Above the fold, the shopper still needs the product, the price and the button.

If a page builder app is doing this for you today, check what it actually adds. In many stores it is a layout layer that the theme can now do natively, which I covered in [the post on app bloat](/blog/shopify-app-bloat-build-it-yourself-with-ai/).

## Does storytelling on the product page help conversion?

It helps when every story element carries a selling point, builds trust or answers an objection. A scent story that says why the fragrance lasts on the skin does work. A paragraph about the brand's values that repeats the About page does little. I read the section headlines on their own, top to bottom. If they still sell the product, the story is doing its job.

Test it like anything else. Pick one product with steady traffic, add the story sections, and compare add to cart and revenue per visitor over a few weeks. I wrote about [how to run tests like this on Shopify](/blog/ab-testing-on-shopify/).

## Questions I get about this

### Do I need a separate template for every product?

No. Use one template per product type that really looks different, and keep the per product content in metafields. Extra templates are fine for a hero product or a campaign, not for a changed sentence.

### Can the marketing team manage this without a developer?

Yes, once the sections and metafields exist. They edit the story in the product admin and arrange sections in the theme editor. A developer is only needed for a new kind of section.

### Will more sections slow down the product page?

Not if they are plain theme sections with lazy loaded images below the fold. A page builder or a widget app loading its own scripts is usually the heavier option.

### Where do I start if my product pages are all the same?

Pick your three best selling products and write down what makes each one different: the material, the scent, the origin, how people use it. That list tells you which metafields and sections you need.

If you'd like me to look at how your product pages are set up before you invest in new content, I'm happy to go through them with you.
