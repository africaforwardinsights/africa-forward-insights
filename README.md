# Africa Forward Insights (AFI) + ONE PLATE — Nairobi Food Access & Supply Chain Research

This repository contains the web platform for **Africa Forward Insights (AFI)** — an independent African business intelligence, market research, economic analysis, trade insights, investment perspectives, connectivity, tourism, and sustainable economic development platform — including **ONE PLATE — Nairobi Food Access & Supply Chain Research**.

## Overview

- **Main Platform:** Africa Forward Insights (AFI), with a pan-African perspective and a strong East Africa focus.
- **Research Publication (`#oneplate`):** **ONE PLATE — An AFI Research Initiative / ONE PLATE — Nairobi Food Access & Supply Chain Research**, exploring practical, economically sustainable ways to improve access to nutritious and affordable food. Clearly marked **Research in Development** — not an operational food distribution programme, funded project, or formal institutional partnership.
- **Root & Anchor Navigation:** Opens at the top of the AFI homepage on root URLs without a hash (`history.scrollRestoration = 'manual'`, `overflow-anchor: none`, and top-of-page reset on load/`pageshow`/`hashchange`), while `#oneplate` scrolls directly to the ONE PLATE research section when intentionally requested.
- **Newsroom & Editorial Workflow:** Loads published Markdown posts from `africaforwardinsights/africa-forward-insights` (`branch: main`, `directory: content/posts`) and supports content authoring via **Pages CMS** (`https://app.pagescms.org/`).
- **Six-Hour Newsroom Check Cycle:** Runs a scheduled check using `Intl.DateTimeFormat` for local date/time formatting, persists the last successful check timestamp in `localStorage` only after a successful retrieval, and provides a manual **Check for Updates** button with loading, success, and error/unavailable states.

## Publication Structure (`ONE PLATE — Nairobi Food Access & Supply Chain Research`)

1. **Executive Summary**
2. **Food Prices & Household Affordability** (KNBS November 2026 national inflation and retail prices; KNBS 2021 historical Nairobi expenditure baseline)
3. **Nairobi Market Supply & Price Signals** (dynamic wholesale price observations from Esoko with snapshot date **16 December 2026**, reported in native trading units without unverified unit conversions or assumptions about reporting labels)
4. **Kiambu–Nairobi Agricultural Supply Chain** (2024 Kiambu study sample of 460 farmers and 25 key informants; FSD Kenya 37-lot study transport cost range)
5. **Food Loss in Nairobi Markets** (IFPRI November 2026 brief across 23 Nairobi markets and 961 traders, distinguishing quality deterioration from physical loss/discard)
6. **Cold Storage & Commercial Viability**
7. **Food Recovery & Redistribution** (citing Food Banking Kenya's reported 2025 distribution of over 1 million kg strictly as an existing example, without implying partnership)
8. **Initial Research Basket** (clearly labeled *"Proposed research basket — not an official Kenyan dietary standard"*)
9. **Research Methodology**
10. **Preliminary Findings**
11. **Research Gaps**
12. **Sources & References** (with direct links to verified sources, followed by the **Research Status & Disclaimer** notice)

## Repository Structure

```text
.
├── index.html                  # Complete single-file AFI website, ONE PLATE research publication, and newsroom client
├── grok_1793732848049.jpg      # AFI logo and favicon asset
└── content/
    └── posts/                  # Markdown newsroom articles managed via GitHub / Pages CMS
