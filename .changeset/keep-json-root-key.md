---
'@mastra/rag': patch
---

Fixed JSON chunking dropping a top-level key named `root`. The key is now preserved like any other key instead of being mistaken for an internal path placeholder.
