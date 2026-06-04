# Pending & Future Work

This page lists open quote requests and planned future work identified in the [Basecamp project](https://app.basecamp.com/3140673/projects/40828316).

---

## Active Quote Requests (Not Yet Started)

These items are in the **Quote Requests** to-do list and have not been completed as of June 2026:

| Task | Assignee | Description |
|------|----------|-------------|
| Quote Request: California Private Security Organization (CPSO) - Transition from WordPress to Headless | Cierra Romano | Full platform migration from WordPress to a headless architecture |
| Quote Request: Geocoding API (Add to Headless Quote) | Cierra Romano | Geocoding API integration for headless platform |
| Quote Request: Training Progress Bar (Add to Headless Quote) | Rafaela Kurumoto | Training progress bar UI component for headless platform |
| Quote Request: Verification Badges (Add to Headless Quote) | Rafaela Kurumoto | Verification badge system for headless platform |

!!! note "Headless Migration"
    The headless transition quote request represents a significant future architectural change. The current WordPress platform documented here would be replaced or supplemented by a headless frontend (likely Next.js or similar) with a separate backend API.

---

## In-Progress / Paused Items

Some enhancements were paused due to flex account billing constraints during development. Check Basecamp for the latest status on:

- **Changes to Rating Functionality** — Weighted scoring was in development; verify latest deployment status with the dev team
- Any tasks with "flex account in the negatives" comments in Basecamp

---

## Known Gaps in Current Platform

These are features that exist in partial form or are not yet wired up:

| Item | Status | Notes |
|------|--------|-------|
| Audit Logs screen | Template exists, not routed | `dashboard-audit-logs.php` not connected to staff router |
| Guard Messages sidebar link | Commented out | Functionality works; sidebar link disabled |
| Agency Messages sidebar link | Commented out | Functionality works; sidebar link disabled |
| My Bookings (Guard) | Commented out | Screen routed but sidebar link disabled |
| Create Guard (Agency) | Commented out | Screen routed but sidebar link disabled |
| Calendly integration | Partial | Profile field may exist; native booking flow not fully implemented |
| Company dashboard (`/dashboard/company/`) | Legacy | Old route from early development; replaced by agency dashboard |

---

## Recommended Future Enhancements

Based on codebase review and Basecamp discussion history, these are logical next steps not yet quoted:

1. **Enable messaging sidebar links** — Re-enable commented-out message navigation items in guard and agency sidebars
2. **Wire up audit logs screen** — Connect `dashboard-audit-logs.php` to the staff screen router
3. **Calendly native booking** — Complete the scoped Calendly integration for guard profile pages
4. **Verification badges** — Visual trust badges on guard profiles (quoted for headless; could be implemented in WordPress)
5. **Geocoding for guard search** — Location-based guard search/filtering
6. **Training progress bar** — Visual progress indicator on guard training dashboard
7. **Headless API layer** — REST API expansion to support headless frontend migration

---

## How to Request New Work

New feature requests should be submitted through the Basecamp project:

**Project:** [PERALTA MANAGEMENT CO — Website Design & Development](https://app.basecamp.com/3140673/projects/40828316)

1. Add a new to-do to the **Flex Account Tasks** or **Quote Requests** list
2. Include a clear description, acceptance criteria, and any design references
3. Coalition Technologies will provide a time estimate for client approval before work begins
