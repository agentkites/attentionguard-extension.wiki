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

### Claude as a Selector Recovery Tool

When a platform changes their DOM, contributors can use Claude to accelerate recovery:

**Step 1:** Capture the new DOM structure. Open DevTools, find where feed items now live.

**Step 2:** Use this prompt template with Claude:

```
I'm maintaining AttentionGuard, a browser extension that classifies social media
feed items as ads, algorithmic, social, or organic.

[Platform] changed their DOM. The old selector was:
  [old selector]

Here's a sample of the current DOM structure for a feed item:
  [paste HTML snippet]

And here's what a sponsored/promoted item looks like:
  [paste HTML snippet of an ad]

Help me find:
1. A new stable CSS selector for feed items (prefer data attributes over classes)
2. How to distinguish sponsored from organic items
3. Any data attributes or aria labels that might be more stable than class names

Prioritize selectors that are likely to survive future DOM changes.
```

**Step 3:** Verify Claude's suggestions against the live site, update the platform script, submit a PR.

### Why Claude Specifically

- **Large context window** — can analyze full DOM trees without truncation
- **Understands CSS selectors, regex, and DOM structure** natively
- **Can compare before/after** — feed it the old working DOM and the new broken DOM
- **Explains reasoning** — tells you *why* a selector is likely stable (e.g., "this data attribute is used for analytics tracking and unlikely to change")

## Chrome MCP: AI Directly in the Browser

Google's recent [Chrome MCP (Model Context Protocol)](https://developer.chrome.com/docs/devtools/mcp) launch is a game-changer for AttentionGuard development. MCP lets AI models interact directly with Chrome DevTools — inspecting the DOM, executing JavaScript, and reading console output.

### What This Means for Contributors

Instead of manually copying DOM snippets into a chat, you can point Claude directly at the live page:

```
Connect to the Chrome tab open on twitter.com.
Query all elements matching article[data-testid="tweet"].
For each tweet, extract the innerText of the first 3 lines.
Show me which tweets have "Ad" on line 2 — is that still how Twitter marks ads?
```

Claude can then:
- **Inspect the live DOM** to verify if existing selectors still work
- **Query elements** to find new patterns after a platform update
- **Execute JS** to test detection logic in real-time before you write it
- **Read console logs** to debug why a platform script isn't matching

### MCP Workflow for Selector Recovery

1. Open Chrome with `--remote-debugging-port=9222`
2. Navigate to the platform that's broken
3. Connect Claude via MCP
4. Ask it to find what changed and suggest new selectors
5. Test the suggestions live in the same session
6. Update the platform script with verified selectors

This cuts the "selector broke → fixed PR" cycle from hours to minutes.

## Scaling to New Platforms

### Candidate Platforms

These platforms have significant manipulation patterns and large user bases:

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

Adding a platform requires 3 files and takes 1-3 hours depending on complexity.

#### What You'll Create

```
content-scripts/platforms/{platform}.js    ← Detection logic (the main work)
manifest.json                              ← Add URL match + content script entry
background/service-worker.js               ← Add platform metadata
```

#### Step-by-Step

**1. Research the DOM (30-60 min)**

Open the platform, browse it with DevTools open. Answer these questions:
- What element wraps each feed item? (Look for `article`, `[role="feed"] > div`, custom elements)
- How are ads marked? (Text label? CSS class? Data attribute? Hidden JSON?)
- How are recommendations marked? ("Suggested", "For You", algorithm labels?)
- Is it an SPA? (Does the URL change without full page reload?)
- What container should the MutationObserver watch?

Use Chrome MCP with Claude to speed this up significantly.

**2. Write the Platform Script**

Use the template from our [Contributing Guide](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md). The core structure:

```javascript
(function() {
  'use strict';
  const AG = window.AttentionGuard;
  const PLATFORM = 'platformid';
  const COLOR = '#HEXCOLOR';

  // 1. Define patterns (the research from step 1)
  const PATTERNS = [
    { pattern: /Sponsored/i, category: 'ADVERTISING', type: 'ad', severity: 'critical' },
    { pattern: /Suggested for you/i, category: 'SUGGESTED', type: 'algorithmic', severity: 'high' }
  ];

  // 2. Set up session tracking
  const session = AG.createSession();
  const state = AG.createState();

  // 3. Scan function — find items, analyze each, report
  function scan() {
    const items = document.querySelectorAll('your-feed-item-selector');
    items.forEach(el => {
      const id = AG.generateId(PLATFORM, el.innerText);
      const labels = AG.matchPatterns(el.innerText, PATTERNS);
      // Add custom checks (selector-based, attribute-based, etc.)
      const classification = AG.classify(labels, false);
      AG.addToSession(session, id, classification, labels);
    });
    AG.reportStats(PLATFORM, session);
  }

  // 4. Watch for new content
  AG.createWatcher({
    container: document.querySelector('main') || document.body,
    selector: 'your-feed-item-selector',
    onNewContent: scan,
    debounceMs: 800
  }).start();

  scan();
})();
```

**3. Register in manifest.json**

```json
{
  "matches": ["*://*.platform.com/*"],
  "js": [
    "content-scripts/core/attentionguard-core.js",
    "content-scripts/platforms/platform.js"
  ],
  "run_at": "document_idle"
}
```

Also add to `host_permissions` and the `PLATFORMS` object in `background/service-worker.js`.

**4. Test**

- Load the extension in Chrome Developer mode
- Visit the platform, open DevTools Console
- Look for `[Platform AttentionGuard]` logs
- Scroll to trigger MutationObserver and verify new items are caught
- Click the extension icon to verify stats in the popup

**5. Document**

Add a wiki page following the same format as existing platform pages (selectors, patterns, known limitations).

### Prompt Guide for AI-Assisted Platform Research

When using Claude (via MCP or directly) to research a new platform, use these prompts:

**Finding feed items:**
```
Look at the DOM of [platform]. I need to find the repeating element that
wraps each feed item/post/card. Prefer elements with:
- Semantic tags (article, section)
- Data attributes (data-*, aria-*)
- Custom elements
Avoid class names — they may be minified or randomized.
```

**Identifying ad markers:**
```
I'm looking at [platform]'s feed. Compare a regular post and a sponsored post.
What differs between them? Check:
- Text content (does "Sponsored" or "Promoted" appear?)
- Data attributes or aria labels
- Parent/ancestor element differences
- Hidden metadata in script tags or JSON
```

**Testing selector stability:**
```
For the selector [your selector], evaluate how stable it's likely to be:
- Is it a semantic attribute (stable) or a generated class name (fragile)?
- Is it used for accessibility (likely mandated, stable)?
- Does it appear in multiple contexts or is it specific to ads?
```

**Generating the full detection script:**
```
Based on these findings:
- Feed item selector: [selector]
- Ad indicator: [how ads are marked]
- Algorithmic indicator: [how suggestions are marked]

Write an AttentionGuard platform script following the existing pattern.
Use the AG core API (AG.createSession, AG.matchPatterns, AG.classify, etc.).
```

## Contributing for the Cause

AttentionGuard exists because social media platforms are designed to maximize engagement, not user wellbeing. Every "Suggested for you" is an algorithm deciding what you see. Every "Only 3 left!" is a pressure tactic. These patterns are invisible by design.

**What contributors are building:** a transparent layer that makes these hidden patterns visible to everyone.

### Ways to Contribute

| Contribution | Impact | Difficulty |
|---|---|---|
| **Add a new platform** | High — more users protected | Medium |
| **Fix a broken selector** | Critical — keeps existing detection alive | Easy-Medium |
| **Add non-English patterns** | High — extends to global users | Easy |
| **Improve dark pattern detection** | Medium — catches more manipulation | Medium |
| **Report a broken detection** | Helpful — flags issues early | Easy (just open an issue) |

### Getting Started

1. Pick a platform from the [candidate list](#candidate-platforms) or an open [platform request issue](https://github.com/agentkites/attentionguard-extension/labels/platform-request)
2. Fork the repo and load the extension locally
3. Research the DOM (use Chrome MCP + Claude to go fast)
4. Write the platform script using the template above
5. Test, document, and submit a PR

### Resources

- [Contributing Guide](https://github.com/agentkites/attentionguard-extension/blob/main/CONTRIBUTING.md) — Full PR checklist and code template
- [Classification System](Classification-System) — How AD / ALGORITHMIC / SOCIAL / ORGANIC types work
- [Platform Comparison](Platform-Comparison) — See how existing platforms compare in difficulty
- [Chrome MCP Docs](https://developer.chrome.com/docs/devtools/mcp) — Set up AI-assisted browser debugging

Questions? Open an issue or email [hq@agentkite.com](mailto:hq@agentkite.com).
