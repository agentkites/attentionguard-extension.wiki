# Classification System

The core framework (`attentionguard-core.js`) provides shared classification logic used by all platform scripts.

## Types

Every feed item is classified as exactly one type:

| Type | Description |
|---|---|
| `ad` | Paid/sponsored content — someone paid for you to see this |
| `algorithmic` | Platform's algorithm chose this for you |
| `social` | Shown because someone in your network engaged with it |
| `organic` | Content from accounts you actually follow |

## Severity Levels

Each detection label carries a severity:

| Severity | Meaning | Example |
|---|---|---|
| `critical` | Direct advertising/promotion | "Sponsored", "Promoted" |
| `high` | Strong algorithmic manipulation | "Suggested for you", behavioral tracking |
| `medium` | Moderate manipulation signals | Social proof, geo-targeting |
| `low` | Weak signals | Trending, coupon prompts |
| `none` | Organic content | Subscribed content |

## Classification Priority

When an item has multiple labels, `AG.classify()` uses this priority:

1. **AD** — if any label has `type: 'ad'` → classified as ad
2. **SOCIAL** — if any label has `type: 'social'` → classified as social
3. **ALGORITHMIC** — if any label has `type: 'algorithmic'` → classified as algorithmic
4. **ORGANIC** — no labels, or all labels have `type: 'organic'`

Ads always win. A promoted post with social signals is still an ad.

## Manipulation Rate

```
manipulation_rate = (ads + algorithmic + social) / total * 100
```

Only organic content is considered "intentional" — everything else contributes to the manipulation rate.

## Session Tracking

Each platform maintains a session with these counters:

| Counter | What it tracks |
|---|---|
| `total` | All items seen |
| `ads` | Items classified as ad |
| `algorithmic` | Items classified as algorithmic |
| `social` | Items classified as social |
| `organic` | Items classified as organic |
| `categories` | Per-category counts (e.g., `ADVERTISING: 5`, `SUGGESTED: 12`) |
| `severities` | Per-severity counts (`critical`, `high`, `medium`, `low`) |

## Item Deduplication

Each item gets a unique ID (from DOM attributes or a hash of the first 200 characters of its text). Items are only counted once per session — rescanning the same content doesn't inflate numbers.

## MutationObserver

The framework watches for new DOM content using `MutationObserver`:
- Observes the feed container (or `document.body` as fallback)
- Triggers re-scan when new elements matching the platform's selector are added
- Debounced to prevent excessive scanning (800ms–1000ms for the 5 platforms using `AG.createWatcher`)

Note: Facebook and Amazon use custom MutationObservers with their own debounce logic rather than `AG.createWatcher`.
