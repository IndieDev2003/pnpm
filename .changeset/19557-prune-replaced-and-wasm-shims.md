---
"pnpm": patch
---

Fixed stale bin pruning so it recognizes replaced `.cmd` shims (`@GOTO :pnpm`) and WASM shims [#19557](https://github.com/pnpm/pnpm/issues/19557).
