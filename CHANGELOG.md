# Changelog

## 1.0.0 — release preparation

- Validate recovery drafts before rendering and retain unreadable originals locally.
- Reject invalid payment dates and overflowing invoice totals instead of silently omitting income.
- Fix custom bike-model lists for brand names matching JavaScript object properties.
- Export invoice backups through the iOS share sheet with cancellation and failure feedback.
- Update Vite, Vitest, React build tooling, and vulnerable transitive dependencies.
- Align the native version with package.json and require iOS 15.4 for safe invoice writes.
- Move rarely used order form fields (customer's order no., written by, 2nd authorized contact) into a collapsible "More details" section.

App Store signing, validation, upload, public privacy/support links, and listing metadata must
be verified separately before release.
