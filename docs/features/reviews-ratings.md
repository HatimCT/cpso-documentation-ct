# Reviews & Ratings

CPSO includes a quarterly performance review system where agencies rate their mapped guards across six criteria. Guards can flag reviews they dispute, and CPSO staff moderates flagged reviews.

## Review Criteria

Each quarterly review scores the guard on six categories, rated 1–5 (5 = highest):

| Criteria | Weight |
|----------|--------|
| Trustworthiness / Integrity | 35% |
| Reliability | 25% |
| Situational Awareness | 15% |
| Report Writing | 10% |
| Customer Service | 10% |
| Appearance | 5% |

### Weighted Overall Score

The overall score is calculated as a **weighted average** so the result always stays on a 1–5 scale:

```
Overall = (Reliability × 0.25) + (Integrity × 0.35) + (Report Writing × 0.10)
        + (Appearance × 0.05) + (Customer Service × 0.10) + (Situational Awareness × 0.15)
```

!!! important "Weight Changes Apply Forward Only"
    If criteria weights are updated in the future, the new weights apply only to **future reviews**. Previously submitted reviews retain the weights that were active at submission time.

This weighted scoring system was implemented as part of the *"Changes to Rating Functionality"* enhancement requested by the client (Eddie).

## Review Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: Agency submits review
    Pending --> Active: Review saved
    Active --> Flagged: Guard flags review
    Flagged --> Approved: Staff approves (review stands)
    Flagged --> Rejected: Staff rejects (review removed)
    Rejected --> [*]
    Approved --> [*]
```

## Agency: Submitting a Review

1. Navigate to **Rate Guard** or select a guard from **My Guards**.
2. Score each of the six criteria (1–5 stars).
3. Add optional comments per criterion and a general comment.
4. Submit — the guard receives an email and in-app notification.

**Screens:**
- `/dashboard/agency/?screen=rate-guard`
- `/dashboard/agency/?screen=dashboard-select-guard-for-rating`

**Handler:** `admin_post_cpso_agency_rate_guard` → `CPSO_Security_Plugin_Agency`

**Template:** `templates/agency/dashboard-rate-guard.php`

## Guard: Viewing & Flagging Reviews

Guards view all received reviews at `/dashboard/guard/?screen=my-ratings`.

If a guard believes a review is inaccurate, they can **flag it for investigation**. CPSO staff is notified and the review enters moderation.

**Handler:** `admin_post_cpso_guard_flag_review` → `CPSO_Security_Plugin_Guard`

**Template:** `templates/guard/dashboard-my-ratings.php`

## Staff: Moderating Flagged Reviews

Staff reviews flagged items at `/dashboard/staff/?screen=flagged-reviews`.

Staff can:
- **Approve** — the review stands; guard and agency are notified
- **Reject** — the review is removed; agency sees it in Rejected Reviews

**Templates:**
- `templates/staff/dashboard-pending-reviews.php`
- `templates/staff/dashboard-view-review.php`

Agencies view their rejected reviews at `/dashboard/agency/?screen=rejected-reviews`.

## Quarterly Review Reminders

A scheduled cron job sends quarterly email reminders to agencies prompting them to submit guard reviews.

**Cron event:** `cpso_rate_guard_email_event`  
**Handler:** `CPSO_Security_Plugin_Agency::cpso_rate_guard_email_notification()`  
**Email template:** `templates/agency/email-template-ratings-notification.php`

## Rating Description Pop-Up

Criteria descriptions appear in a pop-up/tooltip when agencies hover or click the info icon next to each criterion. Implemented in the theme CSS/JS.

**Completed task:** *"Rating Description Field Pop-Up"*

## Admin View of Guard Reviews

CPSO staff and WordPress administrators can view guard reviews from the staff dashboard guard detail pages.

**Completed task:** *"Allowing Admin Users to See Guard Reviews"*

## Database Tables

| Table | Purpose |
|-------|---------|
| `wp_cpso_reviews` | Review header (reviewer, reviewee, quarter, year, status, flag info, overall_score) |
| `wp_cpso_review_criteria` | Individual criterion ratings and comments |
| `wp_cpso_audit_logs` | Audit trail for moderation actions |

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-reviews.php` | Core review CRUD, scoring, email notifications |
| `templates/partials/guard-rating-breakdown.php` | Reusable star rating display component |
| `templates/agency/dashboard-rate-guard.php` | Agency review submission form |
| `templates/guard/dashboard-my-ratings.php` | Guard review viewing and flagging |
| `templates/staff/dashboard-pending-reviews.php` | Staff flagged review list |
| `templates/guard/email-template-received-review.php` | New review email to guard |
