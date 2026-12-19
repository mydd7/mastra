---
'@mastra/core': patch
---

Fixed `ensureSerializable` returning a top-level BigInt unchanged. A tool result that is a BigInt is now converted to a string, matching how nested BigInts are already handled, so it stays JSON-serializable.
