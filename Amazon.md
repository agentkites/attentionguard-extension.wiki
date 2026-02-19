# Amazon Detection

**Source:** [`content-scripts/platforms/amazon.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/amazon.js)

Amazon detection focuses on search result pages and product pages, identifying sponsored listings and dark patterns (urgency tactics, price anchoring, coupon prompts).

## Feed Item Selector

| Selector | Description |
|---|---|
| `[data-component-type="s-search-result"]` | Search result product card |

Product ID from `data-asin` attribute → `'amz_' + asin`.
Fallback: extract from `a[href*="/dp/"]` link.

**Page type detection:**

| URL Pattern | Page Type |
|---|---|
| `/s` with `k=` or `rh=` params | `search` |
| `/dp/` or `/gp/product/` | `product` |
| `/cart` | `cart` (no scan) |
| `/deal`, `/gp/goldbox`, `/gp/bestsellers` | `search` |
| Everything else | `home` (no scan) |

## Ad / Sponsored Detection

**Selector check:**
```
el.querySelector('.puis-sponsored-label-text, .s-label-popover-default')
```

**Text pattern (first 200 chars, multilingual):**

```
/sponsored|प्रायोजित|gesponsert|sponsorisé|patrocinado/i
```

Supports: English, Hindi, German, French, Spanish.

| Category | Severity |
|---|---|
| `SPONSORED` | `critical` |

## Dark Pattern Detection

### Price Anchoring

Strikethrough pricing that creates an anchoring effect:

**Selector:** `el.querySelector('.a-text-price[data-a-strike="true"]')`

| Category | Severity |
|---|---|
| `PRICE_ANCHORING` | `medium` |

### Urgency / FOMO

Scarcity and time-pressure messaging:

**Patterns:**
```
/only (\d+) left/i     → "Only N left" (extracts quantity)
/order within/i         → Order deadline
/limited time/i         → Time-limited offer
/ends in/i              → Countdown messaging
/deal ends/i            → Deal deadline
/hurry/i                → Urgency language
```

| Category | Severity |
|---|---|
| `URGENCY` | `high` |

**Product page containers checked** (targeted, not full page):
- `#availability`
- `#buybox`
- `#desktop_buybox`
- `#centerCol`
- `#ppd`
- `#unifiedPrice_feature_div`

Uses `textContent` (not `innerText`) to avoid triggering layout reflow on large pages.

### Coupon Prompts

**Selector:** `el.querySelector('.s-coupon-unclipped, #vpcButton')`

| Category | Severity |
|---|---|
| `COUPON` | `low` |

## Organic Detection

Products with no sponsored label, no dark patterns detected → organic.

## Classification Logic

```
Sponsored label found       → AD
Not sponsored + has labels  → ALGORITHMIC
Not sponsored + no labels   → ORGANIC
```

## Supported Amazon Domains

Detection works on all Amazon country domains:
`.com`, `.in`, `.co.uk`, `.de`, `.fr`, `.co.jp`, `.ca`, `.com.au`, `.es`, `.it`, `.nl`, `.com.br`, `.com.mx`, `.sg`

## Known Limitations

- Only search result pages and product pages are scanned (homepage is not analyzed)
- Cart pages are skipped entirely
- Sponsored label selectors (`.puis-sponsored-label-text`) may change
- Urgency text is English-only except for "sponsored" which is multilingual
- Some Amazon marketplace variants may use different DOM structures
- "Only X left" is sometimes legitimate low stock, not always a dark pattern
