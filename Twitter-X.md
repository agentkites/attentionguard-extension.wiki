# Twitter / X Detection

**Source:** [`content-scripts/platforms/twitter.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/twitter.js)

## Feed Item Selector

| Selector | Description |
|---|---|
| `article[data-testid="tweet"]` | Every tweet card in the feed |

Observer watches `[data-testid="primaryColumn"]` for new tweets.

## Ad Detection

Twitter places the ad label as a standalone text line within the tweet's `innerText`. Detection uses two methods:

**Method 1 — Line scanning (primary):**

Split `el.innerText` by newlines. Check lines at index 1–4 for:
- Exact match: `'Ad'`
- Exact match: `'Promoted'`

**Method 2 — Span traversal (fallback):**

Query all `span` elements inside the tweet. Check each leaf span (no children) for:
- `textContent.trim() === 'Ad'`
- `textContent.trim() === 'Promoted'`

Ad detection is handled by a dedicated `isAdTweet()` function (not `AG.matchPatterns`).

| Category | Severity |
|---|---|
| `ADVERTISING` | `critical` |

## Algorithmic Detection

### Social Context Element

The `[data-testid="socialContext"]` element (when present) contains recommendation signals:

| Pattern | Category | Severity |
|---|---|---|
| `/Suggested for you/i` | `SUGGESTED` | `high` |
| `/Because you follow/i` | `SOCIAL_GRAPH` | `high` |
| `/You might like/i` | `SUGGESTED` | `high` |

### "For You" Tab Fallback

If the active tab is **"For you"** (checked via `[role="tab"][aria-selected="true"]`) and no other labels were found, a fallback label is applied:

| Category | Severity | Meaning |
|---|---|---|
| `ALGORITHM_SELECTED` | `low` | Selected by the For You algorithm |

This ensures tweets on the "For You" tab are at minimum tagged as algorithmic, even without explicit signals.

## Social Detection

Detected via `[data-testid="socialContext"]` text:

| Pattern | Category | Severity | Meaning |
|---|---|---|---|
| `/liked$/i` | `SOCIAL_LIKE` | `medium` | Someone you follow liked this |
| `/likes$/i` | `SOCIAL_LIKE` | `medium` | Multiple people liked this |
| `/retweeted$/i` | `SOCIAL_RETWEET` | `medium` | Someone retweeted this |
| `/reposted$/i` | `SOCIAL_REPOST` | `medium` | Someone reposted this |
| `/replied$/i` | `SOCIAL_REPLY` | `low` | Reply in thread |
| `/follows$/i` | `SOCIAL_FOLLOW` | `medium` | Someone you follow follows them |
| `/and \d+ others/i` | `SOCIAL_MULTIPLE` | `high` | Multiple people engaged |

Note: `[data-testid="socialContext"]` is not always present on tweets.

## Organic Detection

A tweet is organic when:
- Not an ad (no "Ad" or "Promoted" text found)
- No social context signals
- Not on the "For you" tab, OR on the "Following" tab

## Known Limitations

- Ad label position in `innerText` can shift if Twitter changes their layout
- `[data-testid="socialContext"]` is not always rendered — some algorithmic tweets may appear organic
- The "For you" vs "Following" tab check depends on `[role="tab"][aria-selected="true"]` selector
- Twitter/X frequently A/B tests UI changes that can break detection
