# Notifications & Email

CPSO sends both **in-app notifications** and **email notifications** for key platform events.

## In-App Notifications

Each role has a notification bell in the dashboard header. Notifications are stored in role-specific database tables and can be marked read or cleared.

### Notification Types by Role

#### Agency Notifications
**Table:** `wp_cpso_agency_in_app_notifications`

Triggers include:
- Guard mapping request accepted/declined
- New review submitted for a guard
- Certificate expiry warnings
- New messages

**AJAX:** `cpso_get_agency_in_app_notifications` → `CPSO_Security_Plugin_Agency`

#### Guard Notifications
**Tables:** `wp_cpso_reviews_notifications`, `wp_cpso_guard_certificates_expiry_notifications`

Triggers include:
- New performance review received
- Certificate/document approved or rejected
- Mapping request received
- Certificate expiry warnings
- New messages

**AJAX:** `cpso_get_guards_in_app_notifications` → `CPSO_Security_Plugin_Guard`

#### Staff Notifications
**Tables:** `wp_cpso_flagged_reviews_notifications`, `wp_cpso_review_certificate_notifications`

Triggers include:
- Guard flags a review for investigation
- New certificate/document pending review
- Staff mapping request from agency

**AJAX:** `cpso_get_staff_reviews_notifications` → `CPSO_Security_Plugin_Staff`

## Email Notifications

All emails are sent via WordPress `wp_mail()`. Staff notification emails are sent to all users with the `administrator` role (retrieved via `CPSO_Security_Plugin::cpso_return_all_staff_email()`).

### Complete Email List

| Trigger | Recipient | Template File |
|---------|-----------|---------------|
| Agency submits performance review | Guard | `templates/guard/email-template-received-review.php` |
| Flagged review resolved (approved) | Agency + Guard | Inline HTML in `class-cpso-reviews.php` |
| Flagged review resolved (rejected) | Agency + Guard | Inline HTML in `class-cpso-reviews.php` |
| Quarterly rating reminder (cron) | Agency | `templates/agency/email-template-ratings-notification.php` |
| Guard certificate expiring soon | Guard | `templates/guard/email-template-cert-expiry-notification.php` |
| Agency certificate expiring soon | Agency | `templates/agency/email-template-cert-expiry-notification.php` |
| Guard/agency uploads document (pending) | All staff | `templates/staff/email-pending-certificates-template.php` |
| Guard/agency uploads document (pending) | All staff | `templates/staff/email-pending-document-template.php` |
| Certificate approved by staff | Guard/Agency | `templates/staff/email-certificate-review-accepted-template.php` |
| Certificate rejected by staff | Guard/Agency | `templates/staff/email-certificate-review-rejected-template.php` |
| Document approved by staff | Guard/Agency | `templates/staff/email-document-review-accepted-template.php` |
| Document rejected by staff | Guard/Agency | `templates/staff/email-document-review-rejected-template.php` |
| Agency sends mapping request | Guard | `templates/guard/email-guard-request-template.php` |
| Mapping request accepted | Guard | `templates/guard/mapping-confirmation-template.php` |
| Mapping request accepted | Agency | `templates/agency/mapping-accepted-notification-template.php` |
| Agency mapping request (no guard subscription) | Staff | `templates/staff/email-guard-request-template.php` |
| Staff assigns guard to agency | Agency | `templates/agency/email-new-guard-assigned-template.php` |
| First message in new conversation | Recipient | Inline `wp_mail()` in message handlers |
| Guard mapping request confirmation | Guard | `templates/guard/email-request-confirmation-template.php` |

## Scheduled Notifications

| Cron Event | Schedule | Handler |
|-----------|----------|---------|
| `cpso_rate_guard_email_event` | Quarterly | Agency review reminders |
| `cpso_guard_certificate_expiry_event` | Daily | Guard cert expiry alerts |
| `cpso_agency_certificate_expiry_event` | Daily | Agency cert expiry alerts |

Registered in `includes/class-cpso-plugin.php` → `cpso_schedule_quarterly_event()`, `cpso_agency_schedule_daily_certificate_expiry_check()`, `cpso_guard_schedule_daily_certificate_expiry_check()`.

## Certificate Notification Bug Fix

A bug affecting certificate notification delivery was identified and resolved.

**Completed task:** *"Certificate Notification Issues"*

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-plugin.php` | Cron registration, `cpso_send_notification()` helper |
| `includes/class-cpso-reviews.php` | Review email notifications |
| `includes/class-cpso-guard.php` | Guard notification handlers |
| `includes/class-cpso-agency.php` | Agency notification handlers |
| `includes/class-cpso-staff.php` | Staff notification handlers |
| `templates/staff/email-*.php` | Staff-facing email templates |
| `templates/guard/email-*.php` | Guard-facing email templates |
| `templates/agency/email-*.php` | Agency-facing email templates |
