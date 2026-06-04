# Job Listings

CPSO integrates with **WP Job Manager** to allow agencies to post security job openings and guards to browse and apply.

## Guard: Browsing Jobs

**Screen:** `/dashboard/guard/?screen=job-listings`  
**Template:** `templates/guard/dashboard-job-listings.php`

Guards can:
- Browse all active job postings
- View job details at `/dashboard/guard/?screen=job-detail`
- Submit applications (linked to guard dashboard)

**Template (detail):** `templates/guard/dashboard-job-detail.php`

## Agency: Managing Jobs

| Screen | Template | Purpose |
|--------|----------|---------|
| `agency-job-postings` | `agency-job-postings.php` | Create and manage job listings |
| `agency-job-submissions` | `agency-job-submissions.php` | View applications received |

Agencies use the `[job_dashboard]` WP Job Manager shortcode embedded in these templates.

## Staff: Network-Wide Job Management

| Screen | Template | Purpose |
|--------|----------|---------|
| `staff-job-postings` | `staff-job-postings.php` | View/manage all job postings |
| `staff-job-submissions` | `staff-job-submissions.php` | View all applications network-wide |

## Post a Job Redirect

The public "Post a Job" WordPress page automatically redirects logged-in users to their role-specific job dashboard:

| Role | Redirects To |
|------|-------------|
| Agency | `/dashboard/agency/?screen=agency-job-postings` |
| Staff | `/dashboard/staff/?screen=staff-job-postings` |
| Guard | `/dashboard/guard/?screen=job-listings` |

This redirect logic is in `ct-theme/functions.php`.

## Custom Application Links

Job application links in the job dashboard are customized to route applicants to the guard dashboard application flow.

**Theme function:** `cpso_applications_column_with_custom_link()` in `ct-theme/functions.php`

## Theme Job Manager Overrides

| Theme File | Override |
|-----------|----------|
| `job_manager/job-dashboard.php` | Custom job dashboard layout |
| `job_manager/content-job_listing.php` | Custom job listing card |

## Key Files

| File | Role |
|------|------|
| `templates/guard/dashboard-job-listings.php` | Guard job browse UI |
| `templates/guard/dashboard-job-detail.php` | Guard job detail/apply UI |
| `templates/agency/agency-job-postings.php` | Agency job management |
| `templates/agency/agency-job-submissions.php` | Agency applications view |
| `templates/staff/staff-job-postings.php` | Staff job management |
| `templates/staff/staff-job-submissions.php` | Staff applications view |
| `wp-content/themes/ct-theme/functions.php` | Redirect and link customization |
| `wp-content/themes/ct-theme/job_manager/` | WP Job Manager theme overrides |

## Third-Party Dependency

WP Job Manager is a free WordPress plugin. Extended features may require WP Job Manager add-ons (client responsibility).
