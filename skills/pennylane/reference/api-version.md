# Pennylane API Version

<!-- api_version: v2 -->
<!-- api_base_url: https://app.pennylane.com/api/external/v2 -->
<!-- docs_url: https://pennylane.readme.io -->
<!-- changelog_url: https://pennylane.readme.io/changelog -->
<!-- last_verified: 2026-02-17 -->
<!-- last_changelog_entry: -->

## Active Migration: Ledger Pagination (2026)

Ledger endpoints are transitioning from offset-based to cursor-based pagination. Until the migration completes, all GET requests to ledger endpoints (journals, ledger_accounts, ledger_entries, ledger entry lines, trial balance, fiscal_years) **must** include the header `X-Use-2026-API-Changes: true`.

| Phase | Date | Behavior |
|-------|------|----------|
| Preview (opt-in) | Jan 14, 2026 | Header required to get cursor pagination |
| Sunset | Apr 8, 2026 | Cursor pagination becomes default |
| Cleanup | Jul 1, 2026 | Old offset pagination permanently removed |

**After April 8, 2026**: The header is no longer needed and can be removed from the skill.

Source: https://pennylane.readme.io/docs/2026-api-changes-guide

## Version Check

To verify the API version is still current, fetch the changelog page and compare with `last_verified` date. If new entries exist, the API may have changed.
