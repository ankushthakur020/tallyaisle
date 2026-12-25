![TallyAisle](images/banner.png)

# TallyAisle

A single-store inventory counting app concept/demo for small grocery and convenience stores — built from real retail counting pain: paper counts, closing-time reconciliation, and expiry checks.

> **Status:** working demo with sample store data, demo-ready. No paying customers yet — this repo documents the product and design; the live app code runs on a hosted full-stack runtime and is not included as a single-file export here.

## What it does
- Dashboard with store overview
- Inventory by aisle/category, with search and add/edit
- Fast count mode with variance sessions
- Lottery counter grouped by denomination
- Low-stock and expiry alerts
- Count history with CSV export
- Reset-to-sample / clear-all for real use
- Mobile-first, CAD

## Design notes
Store owners will not enter every SKU or expiry date, so the direction is a narrow wedge: lottery + tobacco reconciliation, a weekly exceptions-only expiry walk for short-life categories, and closing counts — with done-for-you setup from shelf photos/order sheets.

## Tools
UI/UX design · JavaScript · HTML/CSS
