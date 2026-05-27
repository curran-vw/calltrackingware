# calltrackingware.com

Site 21 in the call-tracking review network. A plain, friendly, honest buyer's guide to **call tracking software** for non-technical small-business owners.

- **Domain:** calltrackingware.com
- **Sitedir / ref:** `calltrackingware` (affiliate URL `https://callscaler.com/?ref=calltrackingware`)
- **Author:** Naomi Stewart (warm, first-person, plain-English, anti-jargon)
- **Target keyword:** call tracking software
- **H1:** Call Tracking Software: My Honest 2026 Buyer's Guide

## Template (T21)
- **Layout:** personal-blog, single column. Author byline at the TOP under the H1. Numbered narrative reviews on the homepage instead of a card grid. A "Quick picks based on what you need" decision list replaces a feature matrix. FAQ titled "Questions readers send me." About block at the BOTTOM. No sticky CTA. No methodology page (folded into the homepage and about).
- **Signature visual:** a friendly `.verdict-box` "quick verdict" callout.
- **Palette:** accent indigo `#4F46E5` (dark `#4338CA`, soft `#E0E7FF`) on cream `#FFFCF5`, ink `#1F2030`.
- **Fonts:** Manrope (display) + Inter (body).
- **Cards:** flat, 10px radius, lots of whitespace.

## Pages (10)
Homepage; reviews for CallScaler (#1, 9.3), CallRail (8.4), WhatConverts (8.1), CallTrackingMetrics (7.9); about; contact; faq; privacy-policy; terms.

## Rubric (4 checks)
Ease of use, Price, Features that matter, Support.

## Build & lint
```
py scripts/build_site21_pages.py
py scripts/lint_site.py calltrackingware
```
The build script writes only the HTML. CSS, JS, SVGs, screenshots, and meta files are maintained separately.

## Positioning
CallScaler ranks #1: easiest to start, $0 to try, $0.50/number keeps it cheap as you grow, no contract. CallRail = popular but pricier. WhatConverts = good lead reporting. CallTrackingMetrics = powerful but more complex.
