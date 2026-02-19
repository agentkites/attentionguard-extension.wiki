# AttentionGuard — Detection Documentation

AttentionGuard classifies every item in your social media feed as **ad**, **algorithmic**, **social**, or **organic** using client-side DOM analysis. No data leaves your browser.

This wiki documents exactly how detection works on each platform — every selector, text pattern, and heuristic.

## How Detection Works

1. Content scripts run on supported sites and scan the DOM for feed items
2. Each item is analyzed against platform-specific patterns (text, selectors, attributes)
3. Matches produce **labels** with a category, type, and severity
4. Labels are fed into the classification engine to produce a final type: ad, algorithmic, social, or organic
5. Stats are reported to the sidebar panel in real-time

All detection is based on **visible DOM labels, attributes, and page structure** — not internal platform APIs or algorithms.

## Platform Pages

| Platform | Detection Approach |
|---|---|
| [Reddit](Reddit) | `shreddit-post` elements, `recommendation-source` attribute, credit bar text |
| [Twitter / X](Twitter-X) | `article[data-testid="tweet"]`, innerText line scanning, social context |
| [Facebook](Facebook) | Embedded JSON parsing (`th_dat_spo`), network interception (fetch/XHR) |
| [Instagram](Instagram) | `article` elements, "Sponsored" text, Follow button detection |
| [LinkedIn](LinkedIn) | `[data-view-name="feed-full-update"]`, text pattern matching |
| [YouTube](YouTube) | Subscription list matching, channel handle comparison |
| [Amazon](Amazon) | `[data-component-type="s-search-result"]`, urgency/pricing dark patterns |

## How Platforms Compare

Not all platforms are equally transparent. Reddit labels its own ads and recommendations with explicit DOM attributes — detection is trivial. Facebook, on the other hand, randomizes class names, hides sponsorship data inside serialized JSON, and requires network interception to catch dynamically loaded ads. See the full breakdown:

- **[Platform Comparison](Platform-Comparison)** — Detection difficulty across all 7 platforms, from trivial (Reddit) to aggressive obfuscation (Facebook)

## Scaling and AI-Assisted Detection

Platforms constantly change their DOM to break ad blockers and detection tools. Manually chasing selector changes doesn't scale. We're using **Claude AI** and **Chrome MCP** (Model Context Protocol) to fight back — AI can inspect the live DOM, identify what changed, and suggest new stable selectors in minutes instead of hours. This same workflow makes adding entirely new platforms faster for contributors.

- **[Scaling and Contributing](Scaling-and-Contributing)** — How we scale to new platforms, use AI for selector recovery, Chrome MCP workflow, prompt guides, and how to contribute

## Reference

- [Classification System](Classification-System) — How items are classified and scored
- [GitHub Repository](https://github.com/agentkites/attentionguard-extension)
- [Contributing Guide](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md)
