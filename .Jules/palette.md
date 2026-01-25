# Palette's Journal

## 2026-01-24 - Dynamic Data Loading via URL Parameters
**Learning:** Hardcoding data sources (like `fetch('file.txt')`) in a static site creates poor UX by limiting the interface to a single view. Users expect to be able to navigate or link to specific content. Supporting query parameters (e.g., `?id=xyz`) is a low-cost, high-impact pattern for static site flexibility.
**Action:** When building viewers for static data, always implement URL parameter handling immediately to support deep linking and dynamic content loading without code changes.

## 2025-04-23 - Internal Navigation vs URL Manipulation
**Learning:** While URL parameters enable deep linking, relying on them as the *primary* navigation method is a developer-centric pattern that alienates non-technical users. Users should never be forced to edit the URL bar to access content. A simple search/lookup form bridges the gap between the data structure and the user interface.
**Action:** Always provide an in-UI method (like a search bar or dropdown) to modify state that drives the view, even if that state is mirrored in the URL.
