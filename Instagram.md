# Instagram Detection

**Source:** [`content-scripts/platforms/instagram.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/instagram.js)

## Feed Item Selectors

| Selector | Description |
|---|---|
| `article` | Feed posts |
| `div[aria-label*="Story by"]` | Story items in the stories bar |

Observer watches `main` container with 1000ms debounce.

## Ad Detection

**Method 1 — Text match:**

```
/\bSponsored\b/i  (word-boundary match on el.innerText)
```

**Method 2 — Leaf element scan:**

Query all `span` and `div` children. Check each leaf element (no children) for exact text `'Ad'`.

| Category | Severity |
|---|---|
| `ADVERTISING` | `critical` |

## Algorithmic Detection

**"Suggested for you" text:**

```
/Suggested for you/i.test(el.innerText)
```

| Category | Severity |
|---|---|
| `SUGGESTED` | `high` |

**Follow button detection:**

If the post contains a button or `[role="button"]` matching `/^Follow$/i` (case-insensitive), the user doesn't follow this account — it was algorithmically inserted.

| Category | Label | Severity |
|---|---|---|
| `SUGGESTED` | `'Not following'` | `medium` |

## Social Detection

Not implemented for Instagram.

## Organic Detection

Posts with no "Sponsored" text, no "Suggested for you", and no Follow button → organic.

**Stories:** All stories are classified as organic. Story ID is extracted from `aria-label` via `/Story by ([^,]+)/i`.

## Post ID Extraction

1. Look for `a[href*="/p/"]` link → extract `/p/([^\/]+)` → `'ig_' + postId`
2. Fallback: hash of `innerText`

## Known Limitations

- Instagram's "Sponsored" label rendering changes frequently
- The Follow button heuristic may false-positive on posts where you recently unfollowed someone
- Stories are all classified as organic — no detection of sponsored stories
- Instagram Reels in the feed are detected as articles but may not contain standard ad markers
