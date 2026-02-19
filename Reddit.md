# Reddit Detection

**Source:** [`content-scripts/platforms/reddit.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/reddit.js)

## Feed Item Selectors

| Selector | Description |
|---|---|
| `shreddit-post` | Standard Reddit post (web component) |
| `shreddit-ad-post` | Reddit ad post (web component) |

Items of type `shreddit-ad-post` are immediately classified as ads before any text analysis.

## Ad Detection

**Element type check:**
- If the element is a `shreddit-ad-post` → ad
- If the element has class `promotedlink` → ad (legacy)

**Text patterns on `[slot="credit-bar"]`:**

| Pattern | Category | Severity |
|---|---|---|
| `/^Promoted$/i` | `ADVERTISING` | `critical` |
| `/Sponsored/i` | `ADVERTISING` | `critical` |

## Algorithmic Detection

Reddit exposes a `recommendation-source` attribute on `shreddit-post` elements that reveals why a post is in your feed.

### Recommendation Source Attribute Values

| Value | Category | Severity | What it means |
|---|---|---|---|
| `geo_popular` | `GEO_TARGETING` | `medium` | Popular in your geographic area |
| `user_to_post` | `PERSONALIZED` | `high` | Personalized based on your activity |
| `good_visits_on_subreddit` | `BEHAVIORAL_TRACKING` | `high` | Based on your browsing behavior |
| `responsive_post_to_post` | `RELATED_CONTENT` | `medium` | Similar to posts you've viewed |
| `top_feed` | `TRENDING` | `low` | Trending content |
| `two_hop_time_on_subreddits_6hr` | `BEHAVIORAL_TRACKING` | `high` | Based on subreddit visit duration |
| `geo_good_visits_posts` | `GEO_TARGETING` | `medium` | Geo + behavioral mix |
| `geo_explore_subreddits` | `GEO_TARGETING` | `medium` | Geo-based subreddit discovery |
| `responsivesimilar` | `RELATED_CONTENT` | `medium` | Content similarity algorithm |

### Credit Bar Text Patterns

| Pattern | Category | Severity |
|---|---|---|
| `/Popular near you/i` | `GEO_TARGETING` | `medium` |
| `/Suggested for you/i` | `PERSONALIZED` | `high` |
| `/Recommended for you/i` | `PERSONALIZED` | `high` |
| `/Because you've visited/i` | `BEHAVIORAL_TRACKING` | `high` |
| `/Similar to r\//i` | `SIMILAR_CONTENT` | `medium` |
| `/Trending/i` | `TRENDING` | `low` |
| `/Top today/i` | `TRENDING` | `low` |

## Social Detection

| Pattern | Category | Severity |
|---|---|---|
| `/Because you follow/i` | `SOCIAL_GRAPH` | `medium` |

## Organic Detection

These `recommendation-source` values map to organic:

| Value | Meaning |
|---|---|
| `home_feed` | Your subscribed subreddit feed |
| `subreddit_page` | Directly browsing a subreddit |

Posts with no matching patterns default to organic.

## Known Limitations

- `recommendation-source` attribute is only present on new Reddit (`shreddit-post` web components)
- Old Reddit (`old.reddit.com`) is not supported
- Reddit may change or remove the `recommendation-source` attribute at any time
- Credit bar text is language-dependent — non-English Reddit may not match patterns
