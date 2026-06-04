# File & Code Map

This reference maps each platform feature to the PHP classes, templates, and assets that implement it.

## Plugin Root

```
wp-content/plugins/cpso-plugin/
├── cpso-security-plugin.php          # Plugin entry point, constants, activation hooks
├── includes/                        # All PHP business logic
├── templates/                       # Dashboard UI templates (PHP)
├── public/
│   ├── js/cpso-public.js           # Frontend AJAX, messaging, search UI
│   └── css/
│       ├── cpso-dashboard.css      # Dashboard-specific styles
│       └── cpso-responsive-fixes.css
└── vendor/                          # Composer autoloader (Cloudinary SDK)
```

## Core Classes

| File | Class | Responsibility |
|------|-------|---------------|
| `includes/class-cpso-plugin.php` | `CPSO_Security_Plugin` | Plugin bootstrap, shortcode routing, REST API, DB table creation, access control, cron scheduling |
| `includes/class-cpso-guard.php` | `CPSO_Security_Plugin_Guard` | All guard-specific logic: profile, certs, mapping, messaging, notifications |
| `includes/class-cpso-agency.php` | `CPSO_Security_Plugin_Agency` | All agency-specific logic: guard management, ratings, training, messaging |
| `includes/class-cpso-staff.php` | `CPSO_Security_Plugin_Staff` | All staff-specific logic: document review, review moderation, guard assignment |
| `includes/class-cpso-reviews.php` | `CPSO_Reviews` | Review CRUD, weighted scoring, review emails |
| `includes/class-cpso-settings.php` | `CPSO_Settings` | Admin settings page (PMPro level IDs) |
| `includes/class-cpso-pmpro-custom-fields.php` | `CPSO_PMPro_Custom_Fields` | PMPro checkout field customization |
| `includes/class-cpso-loader.php` | `CPSO_Security_Plugin_Loader` | WordPress hook/action registrar |
| `includes/class-cpso-activator.php` | `CPSO_Security_Plugin_Activator` | Plugin activation: roles, pages, tables |
| `includes/class-cpso-deactivator.php` | `CPSO_Security_Plugin_Deactivator` | Plugin deactivation cleanup |
| `includes/class-cpso-i18n.php` | `CPSO_Security_Plugin_i18n` | Translation/internationalization |
| `includes/class-cpso-company.php` | `CPSO_Security_Plugin_Company` | Legacy company alias (deprecated) |
| `includes/download-proxy.php` | — | Secure Cloudinary document download proxy |

## Provider / Data Layer

| File | Class | Responsibility |
|------|-------|---------------|
| `includes/Providers/InternalGuardProvider.php` | `InternalGuardProvider` | Query registered WordPress guard users for Global Lookup |
| `includes/Providers/ExternalGuardProvider.php` | `ExternalGuardProvider` | Query BSIS CSV import table for Global Lookup |
| `includes/Providers/InternalGuardObjectProvider.php` | `InternalGuardObjectProvider` | Object-level internal guard data provider |
| `includes/Classes/InternalGuardResult.php` | `InternalGuardResult` | DTO: normalizes internal guard data for display |
| `includes/Classes/ExternalGuardResult.php` | `ExternalGuardResult` | DTO: normalizes external/BSIS guard data for display |
| `includes/Interfaces/GuardResultInterface.php` | `GuardResultInterface` | Interface for guard result objects |
| `includes/Interfaces/GuardDataSourceInterface.php` | `GuardDataSourceInterface` | Interface for guard data providers |

## Feature → File Map

### Dashboards & Routing

| Feature | Primary File | Template(s) |
|---------|-------------|-------------|
| Guard dashboard routing | `class-cpso-plugin.php` → `render_guard_dashboard_shortcode()` | `templates/guard/*` |
| Agency dashboard routing | `class-cpso-plugin.php` → `render_agency_dashboard_shortcode()` | `templates/agency/*` |
| Staff dashboard routing | `class-cpso-plugin.php` → `render_staff_dashboard_shortcode()` | `templates/staff/*` |
| Dashboard page wrapper | `templates/cpso-dashboard-template.php` | — |
| Dashboard access control | `class-cpso-plugin.php` → `cpso_dashboard_access_control()` | — |
| Login redirect | `class-cpso-plugin.php` → `cpso_login_redirect()` | — |
| WP Admin block | `class-cpso-plugin.php` → `cpso_block_wp_admin_access()` | — |

### Global Lookup

| Feature | File |
|---------|------|
| Public homepage search | `templates/homepage/global-lookup.php` |
| Agency search UI | `templates/agency/dashboard-global-lookup.php` |
| Agency guard detail | `templates/agency/dashboard-global-lookup-details.php` |
| Staff search UI | `templates/staff/dashboard-global-lookup.php` |
| Internal guard queries | `includes/Providers/InternalGuardProvider.php` |
| BSIS/CSV guard queries | `includes/Providers/ExternalGuardProvider.php` |
| Public AJAX search | `class-cpso-plugin.php` → `cpso_search_public_api()` |
| Agency AJAX search | `class-cpso-agency.php` → `cpso_search_guards_agency()` |
| Staff AJAX search | `class-cpso-staff.php` → `cpso_search_guards_staff()` |
| Frontend search JS | `public/js/cpso-public.js` |

### Guard Mapping

| Feature | File |
|---------|------|
| Agency initiates mapping | `class-cpso-guard.php` → `cpso_process_map_guard_to_agency()` |
| Staff mapping request | `class-cpso-staff.php` → `cpso_process_request_staff_to_map_guard()` |
| Guard accept/decline | `class-cpso-guard.php` → `review_agency_mapping_request()` |
| Staff direct assign | `class-cpso-staff.php` → `handle_staff_assign_guard()` |
| Guard unassign | `class-cpso-guard.php` → `unassign_guard_from_agency()` |
| Guard mapping UI | `templates/guard/dashboard-my-mapping-requests.php` |
| Agency mapping UI | `templates/agency/dashboard-global-lookup-details.php` |
| Unassigned guards UI | `templates/staff/dashboard-unassigned-guards.php` |

### Reviews & Ratings

| Feature | File |
|---------|------|
| Review submission | `class-cpso-agency.php` (via `admin_post_cpso_agency_rate_guard`) |
| Review flagging | `class-cpso-guard.php` (via `admin_post_cpso_guard_flag_review`) |
| Review moderation | `class-cpso-staff.php` |
| Weighted scoring | `class-cpso-reviews.php` |
| Review emails | `class-cpso-reviews.php` → `send_review_notification_email()` |
| Quarterly cron reminder | `class-cpso-agency.php` → `cpso_rate_guard_email_notification()` |
| Agency rate form | `templates/agency/dashboard-rate-guard.php` |
| Guard ratings view | `templates/guard/dashboard-my-ratings.php` |
| Staff moderation | `templates/staff/dashboard-pending-reviews.php` |
| Rating breakdown partial | `templates/partials/guard-rating-breakdown.php` |

### Documents & Certificates

| Feature | File |
|---------|------|
| Guard upload (REST) | `class-cpso-guard.php` → `cpso_handle_guard_cert_request()` |
| Agency doc upload (REST) | `class-cpso-agency.php` → `cpso_handle_agency_docs_request()` |
| Agency cert upload (REST) | `class-cpso-agency.php` → `cpso_handle_agency_cert_request()` |
| Staff approve/reject | `class-cpso-staff.php` → `cpso_update_pending_certificate_status()` |
| Secure download | `includes/download-proxy.php` |
| Cloudinary upload | `class-cpso-plugin.php` (Cloudinary SDK) |
| Guard upload UI | `templates/guard/guard-certs-dashboard.php` |
| Agency docs UI | `templates/agency/agency-documents-dashboard.php` |
| Agency certs UI | `templates/agency/agency-certs-dashboard.php` |
| Staff review queue | `templates/staff/dashboard-pending-certificates.php` |

### Messaging

| Feature | File |
|---------|------|
| Send message (all roles) | `class-cpso-guard/agency/staff.php` |
| Fetch messages (all roles) | `class-cpso-guard/agency/staff.php` |
| Notification helper | `class-cpso-plugin.php` → `cpso_send_notification()` |
| Guard messages UI | `templates/guard/dashboard-messages.php` |
| Agency messages UI | `templates/agency/dashboard-messages.php` |
| Staff messages UI | `templates/staff/dashboard-messages.php` |

### Subscriptions

| Feature | File |
|---------|------|
| PMPro field customization | `includes/class-cpso-pmpro-custom-fields.php` |
| Level ID settings | `includes/class-cpso-settings.php` |
| Agency access gate | `class-cpso-plugin.php` → `cpso_can_access_agency_features()` |
| PMPro content embed | `templates/dashboard-pmp-content.php` |
| Group member deactivation | `ct-theme/functions.php` |

### Guard Profile

| Feature | File |
|---------|------|
| Guard profile update | `class-cpso-guard.php` → `handle_guard_profile_update()` |
| Agency profile update | `class-cpso-agency.php` → `handle_agency_profile_update()` |
| Staff profile update | `class-cpso-staff.php` → `handle_staff_profile_update()` |
| Work experience update | `class-cpso-guard.php` → `handle_guard_work_exp_update()` |
| Guard edit profile UI | `templates/guard/dashboard-edit-profile.php` |
| Agency edit profile UI | `templates/agency/dashboard-edit-profile.php` |
| User avatar helper | `class-cpso-plugin.php` → `cpso_get_user_avatar()` |
| Credential generation | `class-cpso-plugin.php` → `generate_guard_credentials()` |

## Theme Files (ct-theme)

| File | Feature |
|------|---------|
| `functions.php` | Guard CSV import admin, PMPro group deactivation, job redirect, application links |
| `assets/source/sass/core/_global.scss` | Dashboard layout, sidebar, tables, ratings, forms |
| `assets/source/sass/templates/page.scss` | Dashboard page-specific styles |
| `assets/source/js/global/script.js` | Dashboard sidebar hamburger toggle |
| `job_manager/job-dashboard.php` | WP Job Manager dashboard override |
| `job_manager/content-job_listing.php` | Job listing card override |
| `learndash/ld30/focus/masthead.php` | LearnDash focus mode header override |

## Template Override Mechanism

Templates can be overridden from the theme without modifying the plugin:

```
wp-content/themes/ct-theme/cpso-security-plugin/templates/{slug}.php
```

The plugin checks for theme overrides via `cpso_get_template_part()` in `class-cpso-plugin.php`.
