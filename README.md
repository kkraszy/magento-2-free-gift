# Kkkonrad_FreeGift

Free gifts from Magento cart price rules: when a rule applies, the gift product
is added to the cart at 0.00 — automatically for a single gift, or picked by the
customer from a list when there are several. Everything else (conditions, coupons,
dates, customer groups, priorities) works exactly as in core rules.

![Gift chooser in the cart](docs/images/gift-chooser.png)

## Features

- New rule action **Add free gift (SKUs below)** in Marketing → Cart Price Rules
- One SKU → added automatically at 0.00
- Several SKUs → "Choose your free gift" box in the cart; the customer picks up to *N*
- Gift removed as soon as the rule stops applying (subtotal drops, coupon removed)
- Gift quantity clamped to the allowed number; a gift never merges with a paid line of the same product
- Works with coupons, so "use code PREZENT to get a backpack" is one rule

![Gift added automatically at 0,00 zł](docs/images/gift-auto.png)

## Requirements

- Magento 2.4, PHP 8.1+ (`Magento_SalesRule`, `Magento_Checkout`)
- Hyvä or Luma

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-free-gift.git app/code/Kkkonrad/FreeGift
bin/magento module:enable Kkkonrad_FreeGift
bin/magento setup:upgrade
bin/magento cache:flush
```

## How to use

1. **Marketing → Cart Price Rules → Add New Rule.** Set name, websites, customer groups,
   coupon and dates as usual.
2. **Conditions** — when the gift is due, e.g. *Subtotal (Excl. Tax) equals or greater
   than 150*. Leave empty to give it with every order (or with every coupon use).
3. **Actions:**
   - **Apply** = *Add free gift (SKUs below)*
   - **Free Gift SKUs** = `24-WB01` or `24-MB04, 24-MB03` — simple or virtual products only
   - **Discount Amount** = how many gifts the customer gets (minimum 1)
   - *Apply to the following items only* = which cart items trigger the gift (empty = any)
4. Save and add qualifying products to the cart.

Examples from the demo store:

| Rule | Conditions | Gift SKUs | Result |
|---|---|---|---|
| Gratis: torba do jogi od 150 zł | subtotal ≥ 150 | `24-WB01` | bag added automatically |
| Kupon PREZENT: plecak gratis | coupon `PREZENT` | `24-MB04, 24-MB03` | customer chooses one of two backpacks |

## How it works

- `Model\Calculator` — registered as discount type `kk_free_gift`; the rule
  engine calls it for matching items, it only records "rule fired" on the quote.
- `Plugin\SyncGifts` — around `Quote::collectTotals`: after totals, adds /
  trims / removes gift lines (`Model\Gifts::sync`) and collects once more.
- Gift lines: item option `kk_free_gift` = rule id, custom price 0,
  `no_discount` (so a gift cannot keep its own rule alive via *Apply to*).
- `kkfreegift/cart/add` (POST, form key) — the chooser button; re-validates.

## Not included

- "N gifts per X bought" / spent-amount steps — the gift count is fixed per rule.
- Gift popup on product pages, gift banners, "gift" badge in the cart line
  (it shows as 0,00 zł).
- A customer who deletes an auto-added gift gets it back on the next cart change.
- "Product found in cart" *conditions* (not *Apply to*) still see gift lines;
  don't use a gift SKU in a rule's own conditions.

## Testing

`php Test/scenario.php new add <sku>` then `php Test/scenario.php <quoteId> <op> <arg>`
(ops: add, qty sku=n, giftqty n, coupon CODE, pick ruleId=sku, delete). Run each
step as its own process: Magento caches rule validity per process
(`Utility::canProcessRule`), so a multi-step single-process test lies.
