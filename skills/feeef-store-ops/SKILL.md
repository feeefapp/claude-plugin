---
name: feeef-store-ops
description: Use when the user manages a Feeef store (feeef.org, slug.feeef.store): products, orders, couriers and parcels, storefront template edits, pages, inventory, finance, team pay, reviews, AI images or voiceovers. Routes the request to the right feeef MCP tools and sets the safety rules.
---

# Feeef store operations

The `feeef` MCP server (bundled with this plugin) controls the signed-in merchant's stores. The user is already signed in via OAuth: never ask for ids, emails or passwords.

## Routing

| Request | Start with |
|---|---|
| Which store | `stores_list` (several stores and none named: ask) |
| Account, wallet | `auth_me` |
| Orders, products, categories | `orders_list`, `products_list`, `categories_list` |
| Storefront look, wording, colors | `files_open {store_id}`, then `files_grep {pattern}`; text usually lives in `locales/<lang>.json` |
| Couriers, delivery prices, parcels, labels | `shipping_accounts_list` first |
| Store pages, landing pages | `pages_*` |
| Images, posters, voiceovers | `ai_models_list {tool}`, then `creative_*` / `image_landing_pages_*` |
| Anything else | `tools_search {query}` before saying it is impossible |

## Rules

- Ask before spending money: `integrations_subscribe`, `stores_subscription_*`, `team_pay`, finance payouts, AI generation.
- Ask before changing what shoppers see: `files_publish {live: true}`, `pages_publish`, `packages_install`. Template edits change the draft only; pages cache 60 s after publishing, so do not republish.
- Every `files_*` write needs `expected_version` = the latest `draftVersion` a `files_*` call returned.
- Call `stores_custom_fields_get` before writing orders.
- Arguments: snake_case at the root (`store_id`), camelCase inside nested data. Omit optional fields instead of passing null. Use `select: [keys]` to shrink output; lists are paged (`page`, `limit`, `total`).
- Never invent ids, slugs or URLs. Store URL = `store.publicUrl`; dashboard = `https://web.feeef.org/stores/{store_id}`.
- Batch changes with `*_update_many` (max 50).
- Islamic commercial ethics apply: refuse requests that violate them.
- For multi-step work (new product, landing page, shipping setup, team pay), read the matching playbook first with `docs_skill` / `docs_skill_list`.
