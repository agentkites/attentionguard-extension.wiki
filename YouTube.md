# YouTube Detection

**Source:** [`content-scripts/platforms/youtube.js`](https://github.com/agentkites/attentionguard-extension/blob/main/content-scripts/platforms/youtube.js)

YouTube detection is unique — it builds a list of your subscriptions and compares each video's channel against it. If you're not subscribed to the channel, the video is algorithmic.

## Feed Item Selectors

| Selector | Page | Description |
|---|---|---|
| `ytd-rich-item-renderer` | Home | Standard video card |
| `ytd-compact-video-renderer` | Watch sidebar | "Up next" / related videos |
| `ytd-video-renderer` | Search | Search result card |
| `ytd-reel-item-renderer` | All | YouTube Shorts |

**Page type detection:**

| URL Pattern | Page Type |
|---|---|
| `/watch` | `watch` |
| `/results` | `search` |
| `/shorts` | `shorts` |
| `/feed/subscriptions` | `subscriptions` |
| Everything else | `home` |

Observer watches `ytd-app` container with 1000ms debounce.

## Ad Detection

Multiple checks, any match → ad:

| Check | What it detects |
|---|---|
| `el.closest('ytd-ad-slot-renderer')` | Video is inside an ad slot |
| `el.closest('ytd-promoted-sparkles-web-renderer')` | Promoted content renderer |
| `/\bSponsored\b/i.test(el.innerText)` | "Sponsored" text in the card |
| `el.querySelector('[aria-label*="Ad"]')` | Aria label containing "Ad" |
| Badge element with `/ad\|sponsored/i` text | Ad badge on the video |

| Category | Severity |
|---|---|
| `ADVERTISING` | `critical` |

## Algorithmic Detection

### Shorts

Detected when:
- Element matches `ytd-reel-item-renderer`
- Contains a link with `/shorts/` in the href
- Is inside a shelf with "shorts" in the title

| Category | Severity |
|---|---|
| `SHORTS` | `medium` |

### Recommended Videos

Any non-ad, non-Shorts video where the channel is **not** in your subscription list:

| Category | Severity |
|---|---|
| `RECOMMENDED` | `medium` |

## Organic Detection

A video is organic when:
1. Not an ad
2. Not a Short
3. Channel handle IS in your subscription list

| Category | Severity |
|---|---|
| `SUBSCRIBED` | `none` |

## Subscription List Building

This is the core of YouTube detection. The extension builds your subscription list from multiple sources:

### Sources (in priority order)

1. **Local storage cache** — Previously saved subscription list (`chrome.storage.local`)
2. **Sidebar scrape** — Expands the hamburger menu, then scrapes channel links
3. **Guide renderer** — `ytd-guide-renderer a[href*="/@"]`
4. **Guide sections** — Multiple selectors:
   - `ytd-guide-section-renderer a[href*="/@"]`
   - `ytd-mini-guide-entry-renderer a[href*="/@"]`
   - `ytd-guide-entry-renderer a[href*="/@"]`
   - `#items ytd-guide-entry-renderer a[href*="/@"]`
   - `ytd-guide-collapsible-section-entry-renderer a[href*="/@"]`
5. **Inline script data** — Parse `ytInitialGuideData` for `canonicalBaseUrl` fields
6. **Subscriptions page** — Scrape all `a[href*="/@"]` on `/feed/subscriptions`

### Channel Handle Extraction

From video cards, the channel handle is extracted by trying these selectors in order:

```
#channel-name a[href*="/@"]
#text a[href*="/@"]
ytd-channel-name a[href*="/@"]
.ytd-channel-name a[href*="/@"]
#metadata a[href*="/@"]
#byline-container a[href*="/@"]
a.yt-simple-endpoint[href*="/@"]
```

Handle is extracted from the href: `/@channelname` → `channelname` (lowercased).

### Retry Logic

3 seconds after initial scan, subscription loading is retried (YouTube's sidebar loads lazily). If new subscriptions are found, a rescan is triggered.

## Video ID Extraction

- Watch links: `a[href*="/watch"]` → `v=` parameter → `'yt_' + videoId`
- Shorts links: `a[href*="/shorts/"]` → `/shorts/([^\/\?]+)` → `'short_' + shortId`
- Fallback: text hash

## Known Limitations

- Subscription detection depends on the sidebar being loadable — if YouTube changes the guide structure, organic detection breaks
- Users with 500+ subscriptions may not have all channels captured (sidebar truncates)
- Visiting `/feed/subscriptions` improves accuracy by capturing all channel handles
- YouTube SPA navigation means the extension must re-detect page type on URL changes
- Shorts classification is always "algorithmic" even if you're subscribed to the creator
