---
'@atproto/lex-server': patch
---

On Node.js, upgraded WebSockets now get `ws`'s server defaults for `closeTimeout` and `maxPendingAutoPongs`, which `ws` applies only to the sockets its own server creates. With `ws` 8.19 or later, `close()` destroyed the connection at once instead of completing the closing handshake, so a frame still being compressed was lost and the client saw code 1006. With `ws` 8.23 or later, automatic pongs were not capped, leaving the server open to the ping flood that release fixed.
