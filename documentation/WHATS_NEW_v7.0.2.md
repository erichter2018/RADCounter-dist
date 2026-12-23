## Fixes
- Fixed Clario (InteleOrchestrator) work-unit ledger reads returning empty after the InteleOrchestrator update added CSRF protection (`XSRF-TOKEN` / `X-XSRF-TOKEN`), which caused the misleading *"Clario is connected but returning no studies for your login"* banner.
- Server/HTTP/RPC errors from Clario's ledger endpoint are now reported as RPC errors instead of silently appearing as an empty worklist.
- Distinguished studies returned without work units priced yet from a truly empty ledger, and added debug-level logging (reason and row counts only, no patient data) for failed or zero-row ledger polls.
