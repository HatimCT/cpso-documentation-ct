# Guard–Agency Mapping

Guard–Agency Mapping is the process of linking a guard to a security company. A guard can belong to **one agency at a time**.

## How Mapping Works

```mermaid
sequenceDiagram
    participant Agency
    participant System
    participant Guard
    participant Staff

    Agency->>System: Request to map guard
    alt Guard has paid subscription
        System->>Guard: Mapping request notification
        Guard->>System: Accept or Decline
        System->>Agency: Mapping confirmed notification
    else Guard lacks paid subscription
        System->>Staff: Staff mapping request
        Staff->>System: Assign guard to agency
        System->>Guard: Assignment notification
        System->>Agency: New guard assigned notification
    end
```

## Mapping Request Flow (Standard)

1. **Agency initiates** — From Global Lookup or My Guards, the agency clicks to map a guard.
2. **System checks subscription** — If the guard has an active paid PMPro subscription, a mapping request is sent directly to the guard.
3. **Guard responds** — The guard sees the request in **My Mapping Requests** and accepts or declines.
4. **PMPro Group Account updated** — On acceptance, the guard is added to the agency's PMPro group account (guard seat).
5. **Notifications sent** — Both parties receive email and in-app notifications.

**Handler:** `admin_post_cpso_map_guard_to_agency` → `CPSO_Security_Plugin_Guard::cpso_process_map_guard_to_agency()`

## Staff-Assisted Mapping

If a guard does **not** have a paid subscription, the agency's mapping request is routed to CPSO staff instead:

1. Agency submits mapping request.
2. Staff receives notification.
3. Staff assigns the guard directly from the Staff Dashboard Global Lookup or Unassigned Guards screen.

**Handler:** `admin_post_cpso_request_staff_to_map_guard` → `CPSO_Security_Plugin_Staff::cpso_process_request_staff_to_map_guard()`

## Guard Response

Guards review pending requests at `/dashboard/guard/?screen=my-mapping-requests`.

**Handler:** `admin_post_review_mapping_request` → `CPSO_Security_Plugin_Guard::review_agency_mapping_request()`

Possible outcomes:
- **Accepted** — Guard is mapped; PMPro group membership created
- **Declined** — Request marked declined; agency notified

## Staff Direct Assignment

Staff can bypass the request flow and assign any guard to any agency directly:

**Handler:** `admin_post_cpso_staff_assign_guard` → `CPSO_Security_Plugin_Staff::handle_staff_assign_guard()`

## Unassigning a Guard

When a guard is deactivated or removed from an agency:

- PMPro group member status is updated (theme handler in `ct-theme/functions.php`)
- `CPSO_Security_Plugin_Guard::unassign_guard_from_agency()` is called
- Mapping record in `cpso_mapping_requests` is set to `unassigned`

## Override Mapping Button

Agencies can override the standard mapping flow with a direct override button (completed enhancement: *"Add Button to Agency User that Overrides Guard Mapping"*).

## Guard Subscription Label

Agencies can see each guard's subscription status on the agency guard list (completed enhancement: *"Add Guard's Subscription Label to Agency Page"*).

## Database

Mapping state is stored in `wp_cpso_mapping_requests`:

| Column | Values |
|--------|--------|
| `status` | `pending`, `accepted`, `declined`, `unassigned` |
| `agency_id` | WordPress user ID of the agency |
| `guard_id` | WordPress user ID of the guard |

PMPro group membership is stored in standard PMPro Group Accounts tables (`pmprogroupacct_groups`, `pmprogroupacct_group_members`).

## Email Notifications

| Event | Template |
|-------|----------|
| Mapping request sent to guard | `templates/guard/email-guard-request-template.php` |
| Mapping accepted | `templates/guard/mapping-confirmation-template.php` |
| Mapping accepted (agency) | `templates/agency/mapping-accepted-notification-template.php` |
| Staff mapping request | `templates/staff/email-guard-request-template.php` |
| New guard assigned to agency | `templates/agency/email-new-guard-assigned-template.php` |

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-guard.php` | Guard-side mapping logic |
| `includes/class-cpso-agency.php` | Agency-side mapping initiation |
| `includes/class-cpso-staff.php` | Staff assignment and override |
| `templates/guard/dashboard-my-mapping-requests.php` | Guard request UI |
| `templates/agency/dashboard-global-lookup-details.php` | Agency map-from-search UI |
| `templates/staff/dashboard-unassigned-guards.php` | Staff unassigned guards list |
