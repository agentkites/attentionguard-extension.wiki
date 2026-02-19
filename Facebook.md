# Facebook Detection

**Source:** [`content-scripts/platforms/facebook.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/facebook.js)
**Interceptor:** [`content-scripts/injected/facebook-interceptor.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/injected/facebook-interceptor.js)

Facebook is the most complex platform to analyze. Meta heavily obfuscates their DOM, so detection relies on **embedded JSON parsing** and **network response interception** rather than DOM selectors.

## Detection Strategy

Unlike other platforms, Facebook detection does NOT query DOM elements for feed posts. Instead:

1. **Embedded JSON** — Scan all `<script>` tags for serialized data containing sponsorship markers
2. **Network interception** — Override `window.fetch` and `XMLHttpRequest` to capture GraphQL responses in real-time
3. **Dark pattern scanning** — Regex against script content for manipulation signals

## Ad / Sponsored Detection

**JSON field: `th_dat_spo`**

Facebook embeds sponsorship data in inline scripts. The key marker is `th_dat_spo`:

```
"th_dat_spo": null     → organic (not sponsored)
"th_dat_spo": {...}    → sponsored (any non-null object)
```

Pattern: `/"th_dat_spo":(null|\{[^}]*?\})/g`

| Category | Severity |
|---|---|
| `SPONSORED_POST` | `critical` |

This same pattern is applied to both embedded scripts and intercepted network responses.

## Algorithmic Detection

Detected via TypeName strings in embedded JSON:

| JSON Pattern | Category | What it is |
|---|---|---|
| `PaginatedPeopleYouMayKnowFeedUnit` | `PEOPLE_YOU_MAY_KNOW` | Friend suggestions |
| `SuggestedGroupUnit`, `GroupDiscoverUnit` | `SUGGESTED_GROUPS` | Group suggestions |
| `ReelUnit`, `"__typename":"[^"]*Reel` | `REELS` | Reels content |
| `FriendingRequestsSideFeedUnit` | `FRIEND_REQUESTS` | Friend request prompts |
| `AdsSideFeedUnit` | `SIDE_ADS` | Sidebar advertisements |
| `RemindersSideFeedUnit`, `BirthdayRemindersSideFeedSubUnit` | `REMINDERS` | Reminders |
| `VideoHomeUnit`, `WatchFeedUnit` | `WATCH_FEED` | Watch tab content |
| `people_you_may_know`, `PeopleYouMayKnow` | `PYMK_SIGNAL` | People You May Know |
| `CometFeedStoryFollowButtonStrategy` | `SUGGESTED_FOLLOWS` | Follow suggestions with CTA |
| `FollowProfileActionLink` | `FOLLOW_PROFILE` | Follow profile links |

All classified as `algorithmic` with severity `high`.

## Social Detection

**JSON field: `social_context` → `text`**

Pattern: `/"social_context"\s*:\s*\{[^}]*?"text"\s*:\s*"([^"]+)"/g`

Extracted text (e.g., "John and 3 others liked this") becomes a social label.

| Category | Severity |
|---|---|
| `SOCIAL_CONTEXT` | `medium` |

## Dark Pattern Detection

Regex patterns scanned against all concatenated script content:

| Category | Patterns | Severity |
|---|---|---|
| `SOCIAL_PROOF` | `seen_by`, `SeenBy`, `mutual_friends`, `MutualFriends`, `reaction_count`, `total_count` | `medium` |
| `FOMO_URGENCY` | `is_live`, `live_status`, `LiveNow`, `trending`, `Trending`, `expires`, `expiration` | `high` |
| `AUTOPLAY` | `autoplay`, `auto_play` | `high` |
| `INFINITE_SCROLL` | `has_next_page`, `hasNextPage` | `medium` |
| `VARIABLE_REWARDS` | `new_feed_items`, `has_new`, `unseen_count`, `badge_count`, `unread_count` | `high` |

Each dark pattern produces a count of matches. Labels use `type: 'manipulation'` internally and are added to the session as `algorithmic` classification directly (bypassing `AG.classify()`).

## Network Interception

The Facebook interceptor (`facebook-interceptor.js`) is injected into the **main world** (not the isolated extension world) to access page-level network APIs:

**Overridden APIs:**
- `window.fetch` — captures responses from URLs containing `'graphql'` or `'/api/'`
- `XMLHttpRequest.prototype.open` + `.send` — same URL filter

**Data flow:**
1. Interceptor captures response body text
2. Posts it via `window.postMessage({ type: 'AG_NETWORK_DATA', text: responseText })`
3. Content script receives the message and applies the same `th_dat_spo` and `social_context` parsing

This catches new sponsored posts loaded as you scroll, without needing to rescan the entire DOM.

## Organic Detection

Stories where `th_dat_spo` is `null` and no other signals are detected → classified as organic.

## Known Limitations

- Facebook heavily obfuscates their DOM — no stable CSS selectors exist for feed posts
- `th_dat_spo` field name could be renamed at any time by Meta
- TypeName strings (e.g., `PaginatedPeopleYouMayKnowFeedUnit`) are internal and may change
- Network interception captures GraphQL responses broadly — only sponsorship/social fields are read
- Dark pattern counts are approximate (regex matches, not verified instances)
- Non-English Facebook may use different TypeName strings
