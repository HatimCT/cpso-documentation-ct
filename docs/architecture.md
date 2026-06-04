# System Architecture

## High-Level Overview

```mermaid
flowchart TB
    subgraph Users
        G[Guard]
        A[Agency]
        S[Staff]
        P[Public Visitor]
    end

    subgraph WordPress
        Theme[ct-theme]
        Plugin[CPSO Security Plugin]
    end

    subgraph Dashboards
        GD["/dashboard/guard/"]
        AD["/dashboard/agency/"]
        SD["/dashboard/staff/"]
    end

    subgraph Data
        WPUsers[(wp_users / usermeta)]
        CustomTables[(CPSO Custom Tables)]
        CSVGuards[(cpso_csv_guards — BSIS import)]
    end

    subgraph Integrations
        PMPro[Paid Memberships Pro]
        LD[LearnDash LMS]
        WPJM[WP Job Manager]
        Cloudinary[Cloudinary CDN]
    end

    G --> GD
    A --> AD
    S --> SD
    P --> GlobalLookup[Homepage Global Lookup]

    GD & AD & SD --> Plugin
    GlobalLookup --> Plugin
    Plugin --> CustomTables
    Plugin --> WPUsers
    Plugin --> CSVGuards
    Plugin --> PMPro
    Plugin --> LD
    Plugin --> WPJM
    Plugin --> Cloudinary
    Theme --> Plugin
```

## Plugin Bootstrap

The plugin entry point is `cpso-security-plugin.php`. On `plugins_loaded`, it:

1. Instantiates `CPSO_Security_Plugin` (core orchestrator)
2. Loads Guard, Agency, Staff, and Reviews classes
3. Registers REST API routes, shortcodes, and WordPress hooks
4. Initializes `CPSO_Settings` for admin configuration

## Dashboard Routing

Each role has one WordPress page with a shortcode. Navigation between screens uses a `?screen=` query parameter — no separate WordPress pages per screen.

| Shortcode | Page Slug | Handler Method |
|-----------|-----------|----------------|
| `[cpso_guard_dashboard]` | `/dashboard/guard/` | `render_guard_dashboard_shortcode()` |
| `[cpso_agency_dashboard]` | `/dashboard/agency/` | `render_agency_dashboard_shortcode()` |
| `[cpso_staff_dashboard]` | `/dashboard/staff/` | `render_staff_dashboard_shortcode()` |
| `[cpso_homepage_global_lookup]` | Homepage | `render_homepage_global_lookup_shortcode()` |

All dashboards use the minimal template `templates/cpso-dashboard-template.php`, which adds the body class `cpso-dashboard-template-active` for theme styling.

## Data Sources for Guard Lookup

Global Lookup searches two sources simultaneously:

| Source | Provider Class | Data |
|--------|---------------|------|
| Internal (registered members) | `InternalGuardProvider` | WordPress users with `guard` role + usermeta |
| External (BSIS registry) | `ExternalGuardProvider` | `cpso_csv_guards` table (CSV import) |

Results are normalized through `InternalGuardResult` and `ExternalGuardResult` DTO classes.

## File Uploads

Documents and certificates are uploaded to **Cloudinary** CDN. The plugin stores Cloudinary public IDs and URLs in the `cpso_docs` table. Secure downloads are proxied through `includes/download-proxy.php`.

## Scheduled Tasks (WP-Cron)

| Event | Frequency | Purpose |
|-------|-----------|---------|
| `cpso_rate_guard_email_event` | Quarterly | Remind agencies to submit guard reviews |
| `cpso_guard_certificate_expiry_event` | Daily | Notify guards of expiring certificates |
| `cpso_agency_certificate_expiry_event` | Daily | Notify agencies of expiring certificates |

## Access Control

- `cpso_dashboard_access_control()` — blocks unauthorized users from accessing role dashboards
- `cpso_block_wp_admin_access()` — redirects non-admins away from `/wp-admin/`
- Role + PMPro subscription checks gate agency features

All defined in `includes/class-cpso-plugin.php`.
