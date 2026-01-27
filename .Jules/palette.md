## 2024-05-23 - Search Form Loading State
**Learning:** The application relies on client-side fetching but lacked visual feedback during the asynchronous operation. This creates a risk of double-submissions and leaves users uncertain about the system's status.
**Action:** Always implement a distinct loading state for interactive elements triggering network requests. Disable inputs and provide text/visual feedback (e.g., "Searching...") to improve perceived performance and prevent errors.
