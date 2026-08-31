# Barkhaus

A custom Shopify theme built from scratch for a pet gear store. No Dawn, no page builder, no theme framework. Every section, snippet and template in this repo was written by hand.

## What's in here

- Full storefront: home, collection, product, cart, about, contact, FAQ and the policy pages
- Real products with variants, pricing and photography
- A design system of its own, built on CSS custom properties
- Self hosted fonts, responsive images, lazy loading below the fold
- Mobile first, tested down to 360px

## Stack

- Shopify Liquid, Online Store 2.0 (JSON templates and section groups)
- Plain CSS and vanilla JS, no build step and no framework
- Shopify CLI for local dev and deploys

## Running it locally

```
shopify auth login --store <store>.myshopify.com
shopify theme dev
```

The store and theme id are already set in `shopify.theme.toml`, so once you are logged in:

```
shopify theme dev -e dev
shopify theme push -e live
```

## Live demo

https://barkhaus-smgdbgka.myshopify.com

The store runs on a development plan, so Shopify keeps a password on the storefront. Enter `pitayp` to get in.

## Catalogue

Eleven products across four collections (Walk, Rest, Play, Best sellers), loaded through the Admin GraphQL API with real photography, variants, compare at pricing and sale tags.
