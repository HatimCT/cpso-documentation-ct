# User Roles & Access

## Role Overview

CPSO uses three custom WordPress roles plus standard WordPress administrators.

| Role | WP Slug | Label | Membership Required |
|------|---------|-------|---------------------|
| Guard | `guard` | Guard | Guard subscription (PMPro) |
| Agency | `security_company` | Security Company | Agency subscription (PMPro) |
| Staff | `staff` | CPSO Staff | None (capability-based) |
| Administrator | `administrator` | WordPress Admin | N/A |

## Guard

**Who:** Individual licensed security officers.

**Capabilities:**
- Edit personal profile (photo, bio, guard card number, contact info)
- Upload and manage documents and certificates
- View received agency performance ratings
- Flag disputed reviews for staff investigation
- Accept or decline agency mapping requests
- Access LearnDash training courses
- Browse and apply to job listings
- View work experience history

**Access check:** `user_can( $user_id, 'guard' )`

## Agency (Security Company)

**Who:** Security companies that employ and manage guards.

**Capabilities:**
- All guard-facing features for their own company profile
- View guards mapped to their company (Internal Lookup)
- Search all guards network-wide (Global Lookup)
- Request to map a guard to their company
- Submit quarterly performance reviews for mapped guards
- View guard certificates and documents (for mapped guards)
- Assign LearnDash courses to mapped guards
- Post and manage job listings
- Upload agency compliance documents

**Access check:** Must have the `security_company` role **and** an active PMPro agency membership level.

!!! note "Subscription Gate"
    Agency dashboard features are blocked if the agency's PMPro subscription is inactive or expired. Guards under that agency may also lose access to agency-assigned features.

## Staff (CPSO Admin)

**Who:** CPSO internal team members (e.g. Eddie and the CPSO admin team).

**Capabilities:**
- View and search all guards and agencies (Global Lookup)
- Approve or reject pending guard/agency documents and certificates
- Moderate flagged reviews (approve or reject after guard dispute)
- Assign guards directly to agencies (bypass mapping request flow)
- View unassigned guards
- Manage job postings network-wide
- Send and receive messages with guards and agencies

**Key capabilities (WordPress):**
- `cpso_view_staff_dashboard`
- `cpso_view_all_guards`
- `cpso_view_all_agencies`
- `cpso_moderate_reviews`
- `cpso_view_pending_reviews`
- `cpso_view_flagged_reviews`
- `cpso_staff_create_guard`

Administrators automatically receive all staff capabilities.

## Guard–Agency Relationship

A guard can belong to **one agency at a time**. The relationship is managed through:

1. **PMPro Group Accounts** — the agency's subscription includes guard seat slots.
2. **`cpso_mapping_requests` table** — tracks pending, accepted, declined, and unassigned mapping states.

## Where Roles Are Defined

| File | Purpose |
|------|---------|
| `includes/class-cpso-activator.php` | Creates `guard` and `security_company` roles on plugin activation |
| `includes/class-cpso-plugin.php` → `register_roles_and_caps()` | Creates `staff` role and all CPSO capabilities |
| `includes/class-cpso-settings.php` | Stores PMPro level IDs for guard and agency tiers |

## Login Redirect Logic

After login, users are sent to their dashboard automatically. This is handled in:

```
includes/class-cpso-plugin.php → cpso_login_redirect()
```

Staff and administrators go to `/dashboard/staff/`. Guards go to `/dashboard/guard/`. Agencies go to `/dashboard/agency/`.
