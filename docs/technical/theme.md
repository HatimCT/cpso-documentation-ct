# Theme Customizations

The CPSO platform uses a custom WordPress theme **`ct-theme`** (Coalition Technologies theme) with CPSO-specific overrides for dashboard styling, integrations, and admin tools.

## Theme Location

```
wp-content/themes/ct-theme/
```

## Dashboard Styling

All dashboard screens share a consistent visual design implemented in SCSS and compiled to CSS.

| Source File | Compiled To | What It Styles |
|------------|-------------|---------------|
| `assets/source/sass/core/_global.scss` | `assets/dist/css/core.css` | Dashboard layout, sidebar, tables, star ratings, review forms, search/pagination, training grids, job listings |
| `assets/source/sass/templates/page.scss` | `assets/dist/css/templates/page.css` | Dashboard page-specific layout rules |
| `assets/source/sass/core/_normalize.scss` | — | Body class `cpso-dashboard-template-active` rules; hides mobile menu on dashboards |

Key CSS behaviors:
- Left sidebar navigation with collapsible hamburger on mobile
- Star rating display components
- Data tables for guard lists, reviews, documents
- Form styling for profile edits and document uploads
- LearnDash and PMPro checkbox/radio overrides within dashboards

## Dashboard JavaScript

| File | Purpose |
|------|---------|
| `assets/source/js/global/script.js` | Hamburger menu toggle for `.cpso-dashboard-sidebar` |
| `assets/dist/js/global.js` | Compiled global JS (includes sidebar toggle) |

## Guard CSV Import (Admin Tool)

An admin-only page allows CPSO staff to import guard records from the California BSIS registry CSV file into the `wp_cpso_csv_guards` table.

**Location:** WordPress Admin → CPSO Guard Import  
**File:** `functions.php` → admin page `cpso-guard-import`  
**CSV path:** `wp-content/uploads/cpso/guards.csv`

This powers the External Guard Provider for Global Lookup searches against guards not yet registered on CPSO.

**Related completed task:** *"[QUOTE REQUEST]: Automated Script to Input Guard Information from BSIS to CPSO"*

## Guard Deactivation Handler

When a guard account is deactivated, the theme automatically:
1. Updates the guard's PMPro group member status to inactive
2. Calls `CPSO_Security_Plugin_Guard::unassign_guard_from_agency()` to remove the mapping

**File:** `functions.php` (POST handler for guard deactivation)

## WP Job Manager Integration

| Customization | File | Description |
|--------------|------|-------------|
| Post-a-Job redirect | `functions.php` | Redirects logged-in users to role-specific job dashboard |
| Application link format | `functions.php` → `cpso_applications_column_with_custom_link()` | Custom job application URLs pointing to guard dashboard |
| Job dashboard template | `job_manager/job-dashboard.php` | Theme override of WP Job Manager dashboard |
| Job listing card | `job_manager/content-job_listing.php` | Theme override of job listing display |

## PMPro / Agency Group Management

Agency tier lookup and PMPro group member deactivation logic for guard unassignment.

**File:** `functions.php` (~line 339+)

## LearnDash Customizations

| File | Override |
|------|----------|
| `learndash/ld30/focus/masthead.php` | LearnDash focus mode (course view) header |
| Certificate template hooks | CPSO signature and license number on completion certificates |

**Related task:** *"Add Client Signature and CPSO License # to Certificates"*

## ACF (Advanced Custom Fields) Blocks

The theme includes ACF-powered content blocks used on public-facing pages:

| Block | Template |
|-------|----------|
| Hero | `acf/templates/hero.php` |
| Link List | `acf/templates/linklist.php` |
| Info Box | Used on Resources page |
| CTA, Banner, etc. | Various ACF block templates |

**Related task:** *"Resources Page"*, *"Create New Pages and Link to Resources Page"*

## Template Override for Plugin Templates

The plugin supports theme-level template overrides. To override any plugin template without modifying the plugin:

```
wp-content/themes/ct-theme/cpso-security-plugin/templates/{template-slug}.php
```

The plugin's `cpso_get_template_part()` method checks for theme overrides before falling back to plugin templates.

## Instructor Dashboard Link

Staff dashboard sidebar links to `/instructor-dashboard/` for LearnDash course management outside the CPSO plugin scope.

## Build Process

Theme assets are compiled via npm:

```bash
cd wp-content/themes/ct-theme
npm install
npm start   # watch mode
npm run build  # production build
```

Source files are in `assets/source/`; compiled output is in `assets/dist/`.
