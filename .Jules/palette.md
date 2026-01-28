## 2026-01-28 - Text-File Data Source Pattern
**Learning:** This application uses raw text files (key:value format) as data sources instead of standard JSON APIs. This requires robust client-side parsing to handle inconsistent spacing and delimiters (e.g., "Reg .No" vs "Reg.No").
**Action:** Implement lenient parsing logic for all data fetching. Ensure loading states are visible while fetching/parsing these files, and handle file-not-found errors gracefully with user-friendly messages.
