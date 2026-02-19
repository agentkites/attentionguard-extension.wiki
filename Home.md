# AttentionGuard — Detection Documentation

AttentionGuard classifies every item in your social media feed as **ad**, **algorithmic**, **social**, or **organic** using client-side DOM analysis. No data leaves your browser.

<p align="center">
  <img src="https://raw.githubusercontent.com/agentkites/attentionguard-extension/main/assets/screenshots/linkedin.png" width="250" alt="LinkedIn - 23% intentional" />
  <img src="https://raw.githubusercontent.com/agentkites/attentionguard-extension/main/assets/screenshots/reddit.png" width="250" alt="Reddit - 59% intentional" />
  <img src="https://raw.githubusercontent.com/agentkites/attentionguard-extension/main/assets/screenshots/youtube.png" width="250" alt="YouTube - 0% intentional" />
</p>
<p align="center"><em>Real feed data from LinkedIn, Reddit, and YouTube. How much of your feed did you actually choose?</em></p>

This wiki documents exactly how detection works on each platform — every selector, text pattern, and heuristic.

## How Detection Works

1. Content scripts run on supported sites and scan the DOM for feed items
2. Each item is analyzed against platform-specific patterns (text, selectors, attributes)
3. Matches produce **labels** with a category, type, and severity
4. Labels are fed into the classification engine to produce a final type: ad, algorithmic, social, or organic
5. Stats are reported to the sidebar panel in real-time

All detection is based on **visible DOM labels, attributes, and page structure** — not internal platform APIs or algorithms.

## Platforms

| Platform | Detection Approach |
|---|---|
| [Reddit](Reddit) | `shreddit-post` elements, `recommendation-source` attribute, credit bar text |
| [Twitter / X](Twitter-X) | `article[data-testid="tweet"]`, innerText line scanning, social context |
| [Facebook](Facebook) | Embedded JSON parsing (`th_dat_spo`), network interception (fetch/XHR) |
| [Instagram](Instagram) | `article` elements, "Sponsored" text, Follow button detection |
| [LinkedIn](LinkedIn) | `[data-view-name="feed-full-update"]`, text pattern matching |
| [YouTube](YouTube) | Subscription list matching, channel handle comparison |
| [Amazon](Amazon) | `[data-component-type="s-search-result"]`, urgency/pricing dark patterns |

Not all platforms are equally transparent. Reddit labels its own ads with explicit DOM attributes — detection is trivial. Facebook randomizes class names and hides sponsorship data inside serialized JSON. See **[Platform Comparison](Platform-Comparison)** for the full difficulty breakdown.

## Architecture

- **[Classification System](Classification-System)** — How AD / ALGORITHMIC / SOCIAL / ORGANIC types work, severity levels, session tracking, manipulation rate formula
- **[Platform Comparison](Platform-Comparison)** — Detection difficulty across all 7 platforms, from trivial (Reddit) to aggressive obfuscation (Facebook)

## Contributing

Platforms constantly change their DOM to break detection. With **[Claude Code](https://claude.ai/code)** and **[Chrome MCP](https://developer.chrome.com/docs/devtools/mcp)**, a contributor can clone this repo, point Claude at a live page, and have a working platform script in about 30 minutes. Claude already knows the full codebase — no prompt engineering needed.

- **[Scaling and Contributing](Scaling-and-Contributing)** — How we handle DOM changes, add new platforms with AI-assisted tooling, and how you can help
- **[Contributing Guide](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md)** — PR checklist, code template, step-by-step
- **[GitHub Repository](https://github.com/agentkites/attentionguard-extension)**

## Sponsorship

We're looking for a sponsor from the agentic AI space to help us build an autonomous agent that keeps AttentionGuard alive — monitoring platforms for DOM changes, generating fixes, and scaling to new sites without human intervention. See **[Sponsor AttentionGuard](Sponsorship)** for details.
