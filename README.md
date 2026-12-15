# Africa Forward Insights (AFI) + ONE PLATE — An AFI Initiative

This repository contains the web platform for **Africa Forward Insights (AFI)** — an independent African business intelligence, market research, economic analysis, trade insights, investment perspectives, connectivity, tourism, and sustainable economic development platform — including **ONE PLATE — An AFI Initiative**.

## Overview

- **Main Platform:** Africa Forward Insights (AFI), with a pan-African view and a strong East Africa focus.
- **Dedicated Initiative:** **ONE PLATE — An AFI Initiative** (*"Exploring practical, economically sustainable ways to improve access to nutritious and affordable food"*), presented as a research and partnership initiative within AFI (with Nairobi, Kenya proposed as the initial research location, clearly scoped as an initiative in development rather than an already operational or funded program).
- **Editorial & Newsroom Workflow:** Fetches published Markdown articles from `africaforwardinsights/africa-forward-insights` (`branch: main`, `directory: content/posts`) and supports content authoring via **Pages CMS** (`https://app.pagescms.org/`).
- **Six-Hour Newsroom Check Cycle:** Runs a scheduled check in English using `Intl.DateTimeFormat` for local date/time formatting, persists the last successful check timestamp in `localStorage` only after a successful retrieval, and exposes a manual **Check for Updates** action with loading, success, and error/unavailable states.

## Repository Structure

```text
.
├── index.html                  # Complete single-file responsive site, ONE PLATE section, and newsroom client
├── grok_1793732848049.jpg      # AFI logo and favicon asset
└── content/
    └── posts/                  # Markdown newsroom articles managed via GitHub / Pages CMS
