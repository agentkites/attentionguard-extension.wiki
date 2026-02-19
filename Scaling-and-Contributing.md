# Scaling AttentionGuard — New Platforms, AI-Assisted Detection, and Contributing

AttentionGuard currently supports 7 platforms. This page covers how we plan to scale to more, how we deal with platforms constantly changing their DOM, and how you can contribute.

## The Problem: Platforms Break Selectors

Every platform script depends on DOM selectors and text patterns. Platforms change these regularly — sometimes deliberately to break ad blockers, sometimes as a side effect of redesigns.

**Real examples from AttentionGuard:**
- LinkedIn's `[data-id^="urn:li:activity"]` and `.occludable-update` both stopped working — replaced by `[data-view-name="feed-full-update"]`
- Instagram splits "Sponsored" across multiple nested spans to evade simple text matching
- Facebook randomizes class names on every deploy — no CSS selector has ever been stable

This is the single biggest maintenance challenge. A selector that works today may break tomorrow with no warning.

## Our Approach: AI-Assisted Detection with Claude

Rather than playing an endless game of manually updating selectors, we're building toward **AI-assisted detection** using Claude as a resilience layer.

### How It Works Today

Currently, detection is fully rule-based:

```
Platform script → DOM selectors + regex patterns → Classification
```

Each platform has handwritten selectors and patterns. When they break, a human must inspect the new DOM, find the replacement selector, update the script, and ship a new version.

### Where We're Heading

```
Platform script → Try known selectors → If broken, ask Claude to re-identify
                                        ↓
                              Claude analyzes page structure
                                        ↓
                              Suggests new selectors + patterns
                                        ↓
                              Contributor verifies and merges
```

The idea is not to replace rule-based detection (it's fast and private), but to use AI as a **repair tool** when rules break.

### Claude Code + Chrome MCP + This Repo

When a contributor clones this repo and opens it with [Claude Code](https://claude.ai/code) with Chrome MCP connected, Claude has everything — the full codebase context, every platform script, and live access to the browser DOM.

A contributor can just say:

```
LinkedIn detection is broken. Fix it.
```

That's it. Claude reads the existing `linkedin.js`, sees the old selector, queries the live DOM via Chrome MCP to find what changed, writes the fix, and tests it — all in one go. No copying selectors, no pasting DOM snippets, no explaining the codebase.

## Chrome MCP: AI Directly in the Browser

Google's [Chrome MCP (Model Context Protocol)](https://developer.chrome.com/blog/chrome-devtools-mcp) lets AI models interact directly with Chrome DevTools — inspecting the DOM, executing JavaScript, and reading console output in real-time.

### What This Means for Contributors

Instead of manually copying DOM snippets, Claude can look at the live page itself:

1. Open Chrome with `--remote-debugging-port=9222`
2. Navigate to the platform
3. Claude queries the DOM directly — checks if selectors still work, finds what changed, tests new ones
4. Updates the platform script with verified selectors

**Fixing a broken selector:** Claude can `querySelectorAll` the old selector, see it returns nothing, explore the DOM for the new structure, and suggest the replacement — all in one session.

**Adding a new platform:** Claude can browse the feed, compare ad posts vs organic posts, identify the markers, and write the full platform script. Then test it live in the same session.

This cuts the "selector broke → fixed PR" cycle from hours to minutes.

## Scaling to New Platforms

### Candidate Platforms

| Platform | Key Patterns to Detect | Difficulty Estimate |
|---|---|---|
| TikTok (web) | Sponsored content, "For You" vs Following | Medium — SPA with dynamic content |
| Pinterest | Promoted Pins, "More like this" | Easy — clear ad labels |
| Snapchat (web) | Spotlight recommendations | Medium — limited web presence |
| Threads | Suggested posts (Meta platform) | Hard — same obfuscation as Instagram |
| Quora | Promoted answers, recommended spaces | Easy — text labels visible |
| Flipkart | Sponsored listings, urgency tactics | Easy — similar to Amazon |
| News sites | Sponsored articles, native advertising | Varies — each site different |

### How to Add a New Platform

Adding a platform takes about **30 minutes** with Claude Code and Chrome MCP. Without AI tools, expect 1-2 hours.

You'll touch 3 files:

```
content-scripts/platforms/{platform}.js    ← Detection logic
manifest.json                              ← URL match + content script entry
background/service-worker.js               ← Platform metadata
```

#### The Fast Way (Claude Code + Chrome MCP)

1. Clone the repo, open it with Claude Code
2. Open Chrome with remote debugging, navigate to the target platform
3. Tell Claude: *"Add AttentionGuard support for [platform]. The Chrome MCP is connected. Look at the page, figure out the selectors, and write the platform script."*
4. Claude inspects the live DOM, references existing platform scripts for patterns, writes the script, registers it in the manifest, and tests it
5. Review the output, submit a PR

Claude already knows every pattern from the 7 existing platforms. It knows Reddit uses data attributes, Twitter uses line scanning, Facebook needs JSON parsing. It'll pick the right approach for the new platform.

#### The Manual Way

**1. Research the DOM (~15 min)**

Open the platform with DevTools. Find:
- What element wraps each feed item
- How ads are marked (text, attribute, class, hidden JSON)
- How recommendations are marked
- Whether it's an SPA (URL changes without reload)

Reference existing scripts for what to look for — `reddit.js` is the simplest example, `facebook.js` is the most complex.

**2. Write the Platform Script (~10 min)**

Follow the template from [CONTRIBUTING.md](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md). The core structure:

```javascript
(function() {
  'use strict';
  const AG = window.AttentionGuard;
  const PLATFORM = 'platformid';
  const COLOR = '#HEXCOLOR';

  const PATTERNS = [
    { pattern: /Sponsored/i, category: 'ADVERTISING', type: 'ad', severity: 'critical' },
    { pattern: /Suggested for you/i, category: 'SUGGESTED', type: 'algorithmic', severity: 'high' }
  ];

  const session = AG.createSession();
  const state = AG.createState();

  function scan() {
    const items = document.querySelectorAll('your-feed-item-selector');
    items.forEach(el => {
      const id = AG.generateId(PLATFORM, el.innerText);
      const labels = AG.matchPatterns(el.innerText, PATTERNS);
      const classification = AG.classify(labels, false);
      AG.addToSession(session, id, classification, labels);
    });
    state.scanCount++;
    AG.reportStats(PLATFORM, session);
  }

  const watcher = AG.createWatcher({
    container: document.querySelector('main') || document.body,
    selector: 'your-feed-item-selector',
    onNewContent: scan,
    debounceMs: 800
  });
  watcher.start();
  state.observer = watcher;
  state.isWatching = true;

  AG.notifyActive(PLATFORM);
  AG.registerPlatform(PLATFORM, session, scan);
  scan();
})();
```

**3. Register and Test (~5 min)**

Add the content script entry to `manifest.json`, add platform metadata to `background/service-worker.js`, load the extension, and verify logs appear in the console.

## Contributing for the Cause

AttentionGuard exists because social media platforms are designed to maximize engagement, not user wellbeing. Every "Suggested for you" is an algorithm deciding what you see. Every "Only 3 left!" is a pressure tactic. These patterns are invisible by design.

**What contributors are building:** a transparent layer that makes these hidden patterns visible to everyone.

### Ways to Contribute

| Contribution | Impact | Difficulty | Time |
|---|---|---|---|
| **Add a new platform** | High — more users protected | Medium | ~30 min with Claude Code |
| **Fix a broken selector** | Critical — keeps existing detection alive | Easy | ~10 min |
| **Add non-English patterns** | High — extends to global users | Easy | ~15 min |
| **Improve dark pattern detection** | Medium — catches more manipulation | Medium | ~30 min |
| **Report a broken detection** | Helpful — flags issues early | Easy | 2 min (open an issue) |
| **Update wiki docs** | Helpful — keeps documentation accurate | Easy | ~10 min |

### Updating the Wiki

When you add a new platform or fix detection logic, the wiki should be updated too. The wiki is a separate git repo:

```bash
git clone https://github.com/agentkites/attentionguard-extension.wiki.git
cd attentionguard-extension.wiki
```

GitHub Wikis don't support pull requests, so include your wiki updates as markdown files in the same PR as your code changes. When adding a platform or fixing detection, add a `wiki/` folder in your PR with the new or updated markdown files. We'll copy them to the wiki after merging.

**Adding a new platform page:**
1. Copy an existing platform page (e.g., `Reddit.md`) as a template
2. Follow the same structure: Feed Item Selectors, Ad Detection, Algorithmic Detection, Social Detection, Organic Detection, Known Limitations
3. Include the new page and updated `Home.md` / `_Sidebar.md` in your PR under `wiki/`

**Fixing existing docs:**
If you fix a broken selector or change detection logic, include the updated wiki page in your PR so the docs stay in sync with the code.

### Getting Started

1. Pick a platform from the [candidate list](#candidate-platforms) or an open [platform request issue](https://github.com/agentkites/attentionguard-extension/labels/platform-request)
2. Fork the repo, clone it, open it with Claude Code
3. Set up Chrome MCP for live DOM inspection ([Chrome MCP docs](https://developer.chrome.com/blog/chrome-devtools-mcp))
4. Tell Claude what platform you're adding — it already knows the codebase
5. Review, test, submit a PR

### Resources

- [Contributing Guide](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md) — Full PR checklist and code template
- [Classification System](Classification-System) — How AD / ALGORITHMIC / SOCIAL / ORGANIC types work
- [Platform Comparison](Platform-Comparison) — Detection difficulty across all 7 platforms
- [Chrome MCP Docs](https://developer.chrome.com/blog/chrome-devtools-mcp) — Set up AI-assisted browser debugging

Questions? Open an issue or email [hq@agentkite.com](mailto:hq@agentkite.com).
