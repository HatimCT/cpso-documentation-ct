# Subscriptions (PMPro)

CPSO uses **Paid Memberships Pro (PMPro)** with **Group Accounts** to manage guard and agency subscriptions and control platform access.

## Membership Levels

Two primary membership tiers are configured via the CPSO Settings admin page:

| Level | Setting Key | Who Uses It |
|-------|------------|-------------|
| Guard Level | `guard_level_id` | Individual security guards |
| Agency Level | `agency_level_id` | Security companies |

**Settings file:** `includes/class-cpso-settings.php`

## Agency Subscription Tiers

Agencies subscribe based on the number of guard seats (employees) they need. PMPro Group Accounts allows the agency subscription to include a defined number of guard sub-accounts.

When a guard is mapped to an agency:
1. A PMPro group member record is created linking the guard to the agency's group.
2. The guard gains access to agency-assigned features (training, ratings visibility, etc.).

When a guard is unassigned:
- Their PMPro group member status is deactivated (handled in `ct-theme/functions.php`).

## Access Control

Agency dashboard features require **both**:
1. The `security_company` WordPress role
2. An **active** PMPro agency membership

**Check method:** `CPSO_Security_Plugin::cpso_can_access_agency_features($user_id)`

Guards require an active guard-level PMPro subscription for full platform access.

## PMPro Checkout Customization

The registration/checkout flow is customized for CPSO via `includes/class-cpso-pmpro-custom-fields.php`:

- Guard Card Number (GCN) field on guard registration
- Field validation and requirements
- Handling of existing users attempting to re-register
- Custom field display on membership account pages

## Agency Dashboard: Membership Screens

Agencies manage their subscription from within the dashboard:

| Screen | Content |
|--------|---------|
| `membership-account` | PMPro account details (via `dashboard-pmp-content.php`) |
| `membership-orders` | PMPro order/billing history |

## Guard Subscription Label

Agencies can see each mapped guard's subscription status (active/inactive) on their guard list.

**Completed task:** *"Add Guard's Subscription Label to Agency Page"*

## MemberPress → PMPro Migration

The platform originally scoped MemberPress but was migrated to Paid Memberships Pro. An urgent task was completed to address the expiring MemberPress license during this transition.

**Completed task:** *"[URGENT]: MemberPress License is expiring in 1 week"*

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-pmpro-custom-fields.php` | Checkout/registration field customization |
| `includes/class-cpso-settings.php` | PMPro level ID configuration |
| `includes/class-cpso-plugin.php` | `cpso_can_access_agency_features()`, subscription checks |
| `templates/dashboard-pmp-content.php` | Embeds PMPro pages in agency dashboard |
| `wp-content/themes/ct-theme/functions.php` | Group member deactivation on guard unassign |

## Third-Party Dependency

PMPro and PMPro Group Accounts are licensed third-party plugins. The client is responsible for PMPro licensing and renewal (not included in development scope).
