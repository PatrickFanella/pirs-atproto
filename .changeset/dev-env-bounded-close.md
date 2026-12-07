---
'@atproto/dev-env': patch
---

`TestNetwork.close()` gives its drain and its shutdown 15 seconds each. On a stall it logs the stage and the parts still pending and moves on, instead of hanging a test file's `afterAll` until the hook timeout. Failures inside the limit still reject.
