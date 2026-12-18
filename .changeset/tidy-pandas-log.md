---
'@mastra/isolated-vm': patch
---

Fixed console output logged after an `await` sometimes missing from the logs returned by the isolated-vm Code Mode transport. Log lines are now forwarded to the host synchronously, so every line a program logs is captured before the run resolves.

Related to #33827.
