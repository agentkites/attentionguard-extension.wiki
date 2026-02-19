# How 7 Platforms Hide Ads and Manipulation in Their DOM

Reddit tells you exactly why every post is in your feed. Facebook makes you intercept network requests just to find out if something is an ad.

We built [AttentionGuard](https://github.com/agentkites/attentionguard-extension) to detect manipulation across 7 major platforms. This page documents what we found: **the more a platform profits from advertising, the harder they make it to detect.**

## What AttentionGuard Actually Detects

AttentionGuard is not an ad blocker. Ads are one signal — here's what each platform script really does:

| Category | Examples | Scripts doing this |
|---|---|---|
| Ad detection | Sponsored, Promoted labels | All 7 |
| Algorithmic feed manipulation | "Suggested for you", For You tab, recommendation-source tracking | Reddit, Twitter, LinkedIn, YouTube, Instagram |
| Social pressure signals | "X likes this", "reposted", "and 47 others" | Twitter, LinkedIn, Facebook |
| FOMO/Urgency | "Only 3 left", "deal ends", live status, expiration | Amazon, Facebook |
| Behavioral tracking signals | `GEO_TARGETING`, `PERSONALIZED`, `BEHAVIORAL_TRACKING` | Reddit |
| Variable rewards | `new_feed_items`, `unseen_count`, `badge_count` | Facebook |
| Price manipulation | Strikethrough anchoring, coupon prompts | Amazon |

## The Spectrum

| Obfuscation | Platform | How they mark ads | What it takes to detect |
|---|---|---|---|
| **None** | Reddit | `recommendation-source` attribute on every post | Read one HTML attribute |
| **Minimal** | Amazon | `.puis-sponsored-label-text` CSS class | Query a selector |
| **Minimal** | LinkedIn | "Promoted" as plain text | String match |
| **Moderate** | Twitter/X | "Ad" buried as a text node in the tweet | Line-by-line text scanning |
| **Moderate** | Instagram | "Sponsored" as text + "Ad" in leaf spans | `innerText` regex + leaf element scan |
| **Complex** | YouTube | No "recommended" label exists | Build user's subscription list, compare every video |
| **Aggressive** | Facebook | Randomized DOM, no text labels, data in serialized JSON | Override `window.fetch`, parse `<script>` tags |

---

## Reddit: They Tell You Everything

Reddit is the most transparent platform we've analyzed. Every post is a `<shreddit-post>` web component with a `recommendation-source` attribute that reveals *exactly* why it's in your feed:

```html
<!-- Reddit literally labels why this post is in your feed -->
<shreddit-post
  recommendation-source="two_hop_time_on_subreddits_6hr"
  permalink="/r/programming/comments/..."
  ...>
```

That attribute value — `two_hop_time_on_subreddits_6hr` — means Reddit tracked how long you spent on related subreddits over the last 6 hours and used that to target you. They're not hiding it. It's right there in the DOM.

Some of the values we've seen (there are more — see [Reddit](Reddit) for the full list):

| Attribute Value | What Reddit is saying |
|---|---|
| `two_hop_time_on_subreddits_6hr` | "We tracked how long you spent on related subreddits" |
| `user_to_post` | "We personalized this based on your activity" |
| `good_visits_on_subreddit` | "You visit this subreddit a lot" |
| `geo_popular` | "This is popular in your area" |
| `home_feed` | "You're subscribed to this" (organic) |

Ads? They don't even try to blend in — they use a completely separate element:

```html
<!-- Ads are a different element entirely -->
<shreddit-ad-post ...>
```

**Detection:** Read attributes. That's it.

---

## Amazon: Clean CSS Classes

Amazon uses stable, semantic CSS classes. Sponsored products have a clear label:

```html
<span class="puis-sponsored-label-text">Sponsored</span>
```

Dark patterns are equally readable — price anchoring uses a data attribute:

```html
<span class="a-text-price" data-a-strike="true">$49.99</span>  <!-- "original" price -->
<span class="a-price">$29.99</span>                             <!-- "deal" price -->
```

Urgency tactics ("Only 3 left!") appear as plain text in predictable containers (`#availability`, `#buybox`).

**Detection:** CSS selectors + regex. Stable and predictable.

---

## LinkedIn: Plain Text, Unstable Selectors

LinkedIn's manipulation signals are plain readable text — "Promoted", "Suggested for you", "likes this". Simple string matching works:

```
Promoted              → Ad
Suggested for you     → Algorithmic
John likes this       → Social signal
```

The catch: LinkedIn changes their **feed item selector** frequently. We've been through three already:

```
[data-id^="urn:li:activity"]        ← Dead
.occludable-update                  ← Dead
[data-view-name="feed-full-update"] ← Current (may break again)
```

**Detection:** Easy classification, fragile selectors. When LinkedIn redesigns, detection breaks until someone finds the new selector.

---

## Twitter/X: The Ad Label is Hiding in Plain Sight

Twitter doesn't mark ads with a CSS class or data attribute. The word "Ad" appears as a standalone text node buried in the tweet's `innerText`, typically on line 2 or 3 (after the display name and handle):

```
Display Name
@handle
Ad                  ← This is the only indicator
Tweet content...
```

You can't just search for "Ad" in the full text — it would match any tweet containing the word "ad". You have to split by newlines and check specific line positions:

```javascript
// From our twitter.js — actual ad detection logic
function isAdTweet(el) {
  const lines = el.innerText.split('\n');
  for (let i = 1; i <= Math.min(4, lines.length - 1); i++) {
    const line = lines[i].trim();
    if (line === 'Ad' || line === 'Promoted') return true;
  }
  // Fallback: check leaf spans
  const spans = el.querySelectorAll('span');
  for (let i = 0; i < spans.length; i++) {
    const t = spans[i].textContent.trim();
    if ((t === 'Ad' || t === 'Promoted') && spans[i].childElementCount === 0) {
      return true;
    }
  }
  return false;
}
```

**Detection:** Not obfuscated, but not labeled either. You have to know where to look.

---

## Instagram: Sponsored Labels That Fight Detection

Instagram (Meta) doesn't give you a single clean "Sponsored" element to query. The label is rendered through nested spans, but `el.innerText` collapses them into readable text — so a word-boundary regex works:

```javascript
if (/\bSponsored\b/i.test(el.innerText)) return true;
```

As a second method, we scan every leaf `span` and `div` for the exact text `'Ad'` (a separate, shorter label Instagram also uses):

```javascript
var candidates = el.querySelectorAll('span, div');
for (var i = 0; i < candidates.length; i++) {
  var t = candidates[i].textContent.trim();
  if (t === 'Ad' && candidates[i].childElementCount === 0) return true;
}
```

The other signal is indirect: if a post has a "Follow" button, you don't follow this account, which means the algorithm inserted it:

```javascript
// No "Suggested" label exists — detect it by the Follow button
el.querySelectorAll('button, [role="button"]').forEach(btn => {
  if (/^Follow$/i.test(btn.textContent.trim())) hasFollowButton = true;
});
```

**Detection:** Text matching still works, but Instagram is actively making it harder.

---

## YouTube: The Detection Logic is Simple, the Data Acquisition is Hard

YouTube ad detection is easy — ads live in dedicated elements:

```html
<ytd-ad-slot-renderer>...</ytd-ad-slot-renderer>
<ytd-promoted-sparkles-web-renderer>...</ytd-promoted-sparkles-web-renderer>
```

The hard part: **distinguishing "recommended" from "subscribed."** YouTube doesn't label algorithmic content. A video from a channel you've never heard of looks identical to one from a channel you subscribe to. The only way to tell the difference is to know your subscription list.

So we build it. The extension scrapes your subscriptions from 6 different sources:

1. Local storage cache from previous sessions
2. The sidebar hamburger menu (expanded programmatically)
3. `ytd-guide-renderer` links after sidebar expansion
4. Guide section elements (`ytd-guide-section-renderer`, `ytd-guide-entry-renderer`, etc.)
5. Inline `ytInitialGuideData` in `<script>` tags
6. The `/feed/subscriptions` page (if visited)

Then for every video, we extract the channel handle and check: are you subscribed?

```
Subscribed → Organic
Not subscribed → Algorithmic (the algorithm chose this for you)
```

The sidebar loads lazily, truncates at ~500 subscriptions, and YouTube changes the guide structure periodically. We retry after 3 seconds and rescan if new subscriptions appear.

**Detection:** Simple logic, complex data problem. YouTube isn't obfuscating — they just don't surface the information.

---

## Facebook: Reverse Engineering Meta's Obfuscation

Facebook is on a different level. Here's what you're working with:

**No stable selectors.** Class names are randomized hashes that change on every deploy:

```html
<!-- Facebook's actual DOM — good luck writing a CSS selector -->
<div class="x1yztbdb x1n2onr6 xh8yej3 x1ja2u2z">
  <div class="x78zum5 xdt5ytf x1iyjqo2">
    <div class="x6s0dn4 x78zum5 xdj266r">
      ...
    </div>
  </div>
</div>
```

**No readable labels.** "Sponsored" doesn't appear as scannable text in the DOM. Instead, sponsorship data is buried inside `<script>` tags as serialized JSON:

```javascript
// Hidden deep inside an inline <script> tag
"th_dat_spo": {"__typename":"SponsoreDataType","id":"pfbid..."}  // ← This is an ad
"th_dat_spo": null                                                // ← This is organic
```

We regex through every `<script>` tag on the page looking for this field:

```javascript
const sponsoredPattern = /"th_dat_spo":(null|\{[^}]*?\})/g;
```

**But that only catches ads loaded on initial page load.** When you scroll and Facebook loads new posts via infinite scroll, those come through GraphQL network requests — not in the DOM.

So we inject code into the **main world** (bypassing the extension sandbox) to intercept Facebook's own network calls:

```javascript
// Override window.fetch to intercept GraphQL responses
const originalFetch = window.fetch;
window.fetch = function(url, options) {
  return originalFetch.apply(this, arguments).then(response => {
    const clone = response.clone();
    const urlStr = typeof url === 'string' ? url : (url.url || '');

    if (urlStr.includes('graphql') || urlStr.includes('/api/')) {
      clone.text().then(text => {
        window.postMessage({ type: 'AG_NETWORK_DATA', source: 'fetch', text: text }, '*');
      }).catch(() => {});
    }

    return response;
  });
};
```

We also override `XMLHttpRequest.prototype.open` and `.send` as a fallback. The intercepted response bodies get the same `th_dat_spo` regex treatment.

On top of all this, we detect dark patterns by counting manipulation signals in the script content:

| What we count | Why it matters |
|---|---|
| `new_feed_items`, `has_new`, `unseen_count`, `badge_count`, `unread_count` | Variable reward mechanics (slot machine psychology) |
| `has_next_page`, `hasNextPage` | Infinite scroll — no natural stopping point |
| `autoplay`, `auto_play` | Videos play without consent |
| `is_live`, `live_status`, `LiveNow`, `trending`, `expires`, `expiration` | FOMO / urgency |
| `seen_by`, `mutual_friends`, `reaction_count`, `total_count` | Social proof pressure |

**Detection:** Parse inline JSON, intercept network requests, override browser APIs, regex through script content. Facebook is the only platform where we had to leave the extension sandbox.

---

## What This Tells Us

The platforms that make the most money from advertising put the most effort into hiding it. Reddit — which relies more on community engagement — labels everything. Facebook — whose parent Meta is the [second-largest digital ad platform in the world](https://investor.fb.com/) — makes you reverse engineer their JavaScript bundles.

This isn't a coincidence. The harder it is to detect manipulation, the harder it is to build tools that make users aware of it. That's the point.

AttentionGuard is open source. [See how it works](https://github.com/agentkites/attentionguard-extension), [add a platform](Scaling-and-Contributing), or [install it](https://github.com/agentkites/attentionguard-extension/releases) and check your own feed.
