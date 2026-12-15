# TPA Overhaul — implementation branch

This branch is a **work in progress**, not a completed replacement. The attached specification is authoritative and the original Zen implementation is preserved at `overhaul/zen-reference/`.

## Current audit
- Existing `main` contains a Node/Prisma backend, calendar and attendance migrations, Google connections, notifications and older UI. Do not delete this without verified migrations and restore tests.
- Target: local-first desktop Tauri/Rust/SQLite, vanilla UI, six workspaces, Zen-inspired Focus, offline startup, bidirectional Google sync.
- **Status:** spec/reference imported; production runtime, migrations, screenshots, sync and end-to-end validation NOT TESTED.

See `overhaul/reports/BASELINE.md`. Work through phases in order. No migration should alter user data without a separately tested backup/rollback path.
