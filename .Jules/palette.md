# Palette's Journal

## 2025-10-26 - Initial Setup
**Learning:** This repository started with raw data files but no interface. The "micro-UX improvement" in this context is the creation of the interface itself to bridge the gap between data and user.
**Action:** When a repo lacks a UI, the first step is to establish a semantic, accessible foundation rather than looking for tweaks.

## 2025-10-26 - Security in Vanilla JS
**Learning:** When building simple vanilla JS interfaces, it's easy to default to template literals and `innerHTML`. However, this introduces XSS risks if data sources are untrusted.
**Action:** Always prefer `textContent` and `createElement` / `appendChild` (or `append`) for dynamic content rendering, even for simple prototypes.
