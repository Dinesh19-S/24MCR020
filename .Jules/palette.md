## 2026-02-02 - Async Loading Feedback
**Learning:** Users perceive the application as broken if button clicks don't provide immediate feedback during async operations, even if the operation is fast.
**Action:** Always implement a disabled state and text change (e.g., "Searching...") on submit buttons immediately upon click, before the async promise resolves.

## 2026-02-02 - Accessible Hidden Labels
**Learning:** Using `placeholder` alone is not accessible, but visible labels can clutter a minimal design.
**Action:** Use a robust `.sr-only` utility class to hide labels visually while keeping them accessible to screen readers, ensuring the design remains clean without compromising a11y.
