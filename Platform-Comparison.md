# Platform Comparison — Detection Difficulty

Each platform takes a different approach to surfacing (or hiding) ads, recommendations, and dark patterns in their DOM. This page compares how transparent each platform is and what techniques AttentionGuard uses to work around obfuscation.

## Summary

| Platform | DOM Transparency | Ad Detection | Algorithmic Detection | Technique |
|---|---|---|---|---|
| Reddit | Explicit attributes | Trivial | Trivial | Read attributes |
| Amazon | Stable CSS classes | Easy | N/A (dark patterns instead) | Selectors + regex |
| LinkedIn | Plain text | Easy | Easy | Text matching |
| Twitter/X | Minimal labels | Medium | Easy | Line-by-line text scan |
| Instagram | Light obfuscation | Medium | Medium | Text + Follow button heuristic |
| YouTube | Clear ad slots | Easy | Hard | Subscription list comparison |
| Facebook | Full obfuscation | Hard | Hard | JSON parsing + network interception |

## Easy to Detect

### Reddit

The most transparent platform. Reddit uses semantic custom elements (`shreddit-post`) with an explicit `recommendation-source` attribute that reveals exactly why a post is in your feed. Ads use a separate `shreddit-ad-post` element type. Reddit literally labels its own manipulation in the DOM — detection is just reading attributes and element types.

### Amazon

Straightforward CSS classes. Sponsored labels use `.puis-sponsored-label-text`, price anchoring uses `data-a-strike="true"`, coupons have `.s-coupon-unclipped`. Amazon's DOM is built for automated testing and scraping, so their structure is stable and well-labeled.

### LinkedIn

Text-based patterns in predictable locations. "Promoted", "Suggested for you", "likes this" all appear as plain readable text in the first 800 characters of each post. The main risk is their DOM selectors changing (which has happened), but once you find posts, classification is simple string matching.

## Medium Difficulty

### Twitter/X

Ads don't have a reliable CSS class or attribute. The word "Ad" appears as a standalone text node buried among other metadata. Detection requires scanning line-by-line through `innerText` and checking the first five lines for an exact `"Ad"` or `"Promoted"` match. Promoted tweets also use `[data-testid="socialContext"]` but it's not always present. Not obfuscated, but not labeled either — you have to know where to look.

### Instagram

Meta uses the same obfuscation philosophy here as on Facebook, but less aggressively. "Sponsored" appears as text but is sometimes split across multiple span elements to evade simple text matching. The Follow button heuristic (if you see a "Follow" button, you don't follow this account, so the post was algorithmically inserted) is clever but indirect — there's no "this is a suggestion" label anywhere.

### YouTube

Ad detection itself is easy — ad slots use `ytd-ad-slot-renderer`, Shorts use `ytd-reel-item-renderer`. What's hard is distinguishing **organic from algorithmic**. YouTube doesn't label "this is recommended" — you have to build the user's subscription list by scraping the sidebar, then compare every video's channel against it. The sidebar loads lazily, truncates at ~500 subscriptions, and the guide structure changes periodically. The detection logic is simple; the data acquisition is complex.

## Hard to Detect

### Facebook

By far the hardest platform. Meta deliberately obfuscates everything:

- **No stable DOM selectors** for feed posts — class names are randomized hashes
- **No readable text labels** — "Sponsored" isn't in the DOM as scannable text
- Sponsorship data is buried in **serialized JSON** inside `<script>` tags as a field called `th_dat_spo`
- New sponsored posts loaded via scroll are only catchable by **intercepting `fetch()` and `XMLHttpRequest`** at the network level
- Dark patterns (autoplay, infinite scroll, variable rewards) are detected by regex against raw script content, counting field names like `unseen_count` and `has_next_page`

Facebook is the only platform where AttentionGuard injects code into the **main world** (not the extension's isolated world) to override browser networking APIs. Every other platform works with standard DOM queries from the content script.

## The Pattern

The more a platform profits from advertising, the harder they make detection. Facebook/Meta actively fights ad blockers and detection tools. Reddit, being more developer-friendly, practically hands you the data.

| Obfuscation Level | Platforms | What They Do |
|---|---|---|
| **None** | Reddit | Semantic elements with labeled attributes |
| **Minimal** | Amazon, LinkedIn | Standard CSS classes and visible text |
| **Moderate** | Twitter/X, Instagram | Labels exist but are buried or split across elements |
| **Aggressive** | Facebook | Randomized DOM, data in serialized JSON, requires network interception |
