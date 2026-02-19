# LinkedIn Detection

**Source:** [`content-scripts/platforms/linkedin.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/linkedin.js)

## Feed Item Selectors

All three selectors are queried and results are deduplicated by item ID:

| Selector | Status |
|---|---|
| `[data-view-name="feed-full-update"]` | Current (2025+) |
| `[data-id^="urn:li:activity"]` | Legacy — no longer works |
| `.occludable-update` | Legacy — no longer works |

Item ID from `data-id` attribute, fallback to text hash.

**Text analyzed:** First 800 characters of `el.innerText` only (performance optimization).

## Ad Detection

| Pattern | Category | Severity |
|---|---|---|
| `/Promoted/i` | `ADVERTISING` | `critical` |
| `/Sponsored/i` | `ADVERTISING` | `critical` |

## Algorithmic Detection

| Pattern | Category | Severity | Meaning |
|---|---|---|---|
| `/^Suggested$/m` | `SUGGESTED` | `high` | Exact "Suggested" on its own line |
| `/Suggested for you/i` | `SUGGESTED` | `high` | Personalized suggestion |
| `/Recommended for you/i` | `RECOMMENDED` | `high` | Algorithmic recommendation |
| `/Trending (pages\|posts\|topics)/i` | `TRENDING` | `medium` | Trending content |
| `/Jobs recommended for you/i` | `JOB_RECOMMENDATION` | `medium` | Job suggestions |
| `/Based on your profile/i` | `PERSONALIZED` | `high` | Profile-based targeting |
| `/People you may know/i` | `PEOPLE_SUGGESTION` | `medium` | Connection suggestions |

## Social Detection

LinkedIn has the most detailed social signal detection of all platforms.

### Reaction Patterns

| Pattern | Category | Severity |
|---|---|---|
| `/likes this/i` | `SOCIAL_REACTION` | `medium` |
| `/loves this/i` | `SOCIAL_REACTION` | `medium` |
| `/finds this insightful/i` | `SOCIAL_REACTION` | `medium` |
| `/finds this funny/i` | `SOCIAL_REACTION` | `medium` |
| `/celebrates this/i` | `SOCIAL_REACTION` | `medium` |
| `/supports this/i` | `SOCIAL_REACTION` | `medium` |

### Action Patterns

| Pattern | Category | Severity |
|---|---|---|
| `/reposted/i` | `SOCIAL_REPOST` | `medium` |
| `/commented on this/i` | `SOCIAL_COMMENT` | `medium` |
| `/connections follow/i` | `SOCIAL_GRAPH` | `medium` |

## Organic Detection

Posts with no matching patterns → organic.

## Known Limitations

- LinkedIn changes their DOM structure frequently — the `[data-view-name="feed-full-update"]` selector has broken before
- Only the first 800 characters of each post are analyzed (long posts may have signals cut off)
- LinkedIn serves different DOM structures based on A/B tests
- Non-English LinkedIn may use different text for "Suggested", "Promoted", etc.
- Reaction text patterns are English-only (e.g., "finds this insightful")
