## 2026-02-02 - Async Loading Feedback
**Learning:** Users perceive the application as broken if button clicks don't provide immediate feedback during async operations, even if the operation is fast.
**Action:** Always implement a disabled state and text change (e.g., "Searching...") on submit buttons immediately upon click, before the async promise resolves.

## 2026-02-02 - Accessible Hidden Labels
**Learning:** Using `placeholder` alone is not accessible, but visible labels can clutter a minimal design.
**Action:** Use a robust `.sr-only` utility class to hide labels visually while keeping them accessible to screen readers, ensuring the design remains clean without compromising a11y.

## 2026-02-03 - ID Input UX
**Learning:** Standard text inputs frustrate users when entering alphanumeric codes (IDs) due to auto-correction and capitalization.
**Action:** Always use `type="search"` (for clear button) and `autocorrect="off" autocapitalize="off" spellcheck="false"` for ID/code input fields.

## 2026-02-03 - Keyboard Shortcut Discoverability
**Learning:** Keyboard shortcuts improve power-user efficiency but are invisible by default, leading to low adoption.
**Action:** Pair global shortcuts with a visual indicator (like a `<kbd>` badge) directly within or near the associated UI element to make them discoverable.

## 2026-02-04 - Copy to Clipboard
**Learning:** For alphanumeric IDs like "Register Numbers", users often need to copy them for other systems. Manual selection is error-prone on mobile.
**Action:** Add a one-click "Copy" button with immediate visual feedback (e.g., checkmark icon) next to critical ID fields.
