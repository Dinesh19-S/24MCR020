## 2026-01-30 - Inconsistent Data Normalization
**Learning:** Raw text data sources often have inconsistent formatting (e.g., 'Reg .No' vs 'Reg.No'). A rigid exact-match parser leads to missing data in the UI.
**Action:** Implement robust normalization (trimming, regex cleaning) or comprehensive mapping tables that cover known variations when dealing with legacy/raw data files.

## 2026-01-30 - Dynamic Content Visibility
**Learning:** Screen readers need explicit signals (`aria-live`) when content changes dynamically (e.g., transitioning from loading to error state). Visual toggling (`hidden` class) is insufficient for non-sighted users.
**Action:** Always use `role="status"` for loading indicators and `role="alert"` for error messages to ensure immediate feedback.
