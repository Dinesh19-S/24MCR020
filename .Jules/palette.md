# Palette's Journal

## 2026-01-24 - Dynamic Data Loading via URL Parameters
**Learning:** Hardcoding data sources (like `fetch('file.txt')`) in a static site creates poor UX by limiting the interface to a single view. Users expect to be able to navigate or link to specific content. Supporting query parameters (e.g., `?id=xyz`) is a low-cost, high-impact pattern for static site flexibility.
**Action:** When building viewers for static data, always implement URL parameter handling immediately to support deep linking and dynamic content loading without code changes.
