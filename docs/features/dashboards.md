# Dashboards

Each user role has a dedicated dashboard with a sidebar navigation and screen-based routing.

## How Navigation Works

All screens are accessed via a single WordPress page per role, using the `?screen=` query parameter:

```
/dashboard/guard/?screen=my-ratings
/dashboard/agency/?screen=global-lookup
/dashboard/staff/?screen=pending-certificates
```

The active screen is determined in `render_*_dashboard_shortcode()` methods inside `includes/class-cpso-plugin.php`, which load the matching template from `templates/{role}/`.

---

## Guard Dashboard

**URL:** `/dashboard/guard/`  
**Shortcode:** `[cpso_guard_dashboard]`  
**Sidebar template:** `templates/guard/dashboard-sidebar-guard.php`

| Screen Parameter | Page Title | Template File | Description |
|-----------------|------------|---------------|-------------|
| *(default)* | Dashboard | `dashboard-guard-main.php` | Home: profile summary, ratings overview, cert status |
| `edit-profile` | Edit Profile | `dashboard-edit-profile.php` | Update photo, bio, guard card number, contact details |
| `guard-certs-dashboard` | My Documents | `guard-certs-dashboard.php` | Upload/manage certificates and documents |
| `my-ratings` | My Ratings | `dashboard-my-ratings.php` | View agency reviews; flag disputed reviews |
| `my-mapping-requests` | Mapping Requests | `dashboard-my-mapping-requests.php` | Accept/decline agency mapping requests |
| `my-work-exp` | Work Experience | `my-work-exp.php` | Add current and past employer history |
| `my-trainings` | My Trainings | `dashboard-my-trainings.php` | LearnDash course progress and paid courses |
| `job-listings` | Job Listings | `dashboard-job-listings.php` | Browse available security jobs |
| `job-detail` | Job Detail | `dashboard-job-detail.php` | View and apply to a specific job |
| `my-bookings` | My Bookings | `dashboard-my-bookings.php` | Booking management *(sidebar link currently disabled)* |
| `guard-messages` | Messages | `dashboard-messages.php` | In-app messaging *(sidebar link currently disabled)* |

---

## Agency Dashboard

**URL:** `/dashboard/agency/`  
**Shortcode:** `[cpso_agency_dashboard]`  
**Sidebar template:** `templates/agency/dashboard-sidebar-agency.php`

| Screen Parameter | Page Title | Template File | Description |
|-----------------|------------|---------------|-------------|
| *(default)* | Dashboard | `dashboard-main.php` | Home: guard count, summary widgets |
| `view-my-guards` | My Guards | `dashboard-view-guards.php` | Internal lookup — guards mapped to this agency |
| `global-lookup` | Global Lookup | `dashboard-global-lookup.php` | Search all guards in the CPSO network |
| `global-lookup-details` | Guard Details | `dashboard-global-lookup-details.php` | Full guard profile from global search |
| `view-guard-details` | Guard Profile | `dashboard-view-guard-details.php` | Mapped guard profile, certs, ratings |
| `rate-guard` | Rate Guard | `dashboard-rate-guard.php` | Submit quarterly performance review |
| `dashboard-select-guard-for-rating` | Select Guard | `dashboard-select-guard-for-rating.php` | Choose which guard to rate |
| `rejected-reviews` | Rejected Reviews | `dashboard-rejected-reviews.php` | Reviews rejected after guard flag + staff moderation |
| `agency-documents-dashboard` | Documents | `agency-documents-dashboard.php` | Upload agency compliance documents |
| `agency-certs-dashboard` | Certifications | `agency-certs-dashboard.php` | Upload agency certificates |
| `agency-training` | Training | `agency-training.php` | View available LearnDash courses |
| `assign-courses` | Assign Courses | `assign-courses.php` | Enroll mapped guards in courses |
| `agency-job-postings` | Job Postings | `agency-job-postings.php` | Manage job listings |
| `agency-job-submissions` | Applications | `agency-job-submissions.php` | View job applications |
| `agency-edit-profile` | Edit Profile | `dashboard-edit-profile.php` | Update agency profile |
| `membership-account` | Membership | `dashboard-pmp-content.php` | PMPro account management |
| `membership-orders` | Orders | `dashboard-pmp-content.php` | PMPro order history |
| `create-guard` | Create Guard | `dashboard-create-guard.php` | Create a new guard account *(sidebar disabled)* |
| `agency-messages` | Messages | `dashboard-messages.php` | In-app messaging *(sidebar disabled)* |

---

## Staff Dashboard

**URL:** `/dashboard/staff/`  
**Shortcode:** `[cpso_staff_dashboard]`  
**Sidebar template:** `templates/staff/dashboard-sidebar.php`

| Screen Parameter | Page Title | Template File | Description |
|-----------------|------------|---------------|-------------|
| *(default)* | Dashboard | `dashboard-main.php` | Staff home overview |
| `edit-profile` | Edit Profile | `dashboard-edit-profile.php` | Update staff profile |
| `global-lookup` | Global Lookup | `dashboard-global-lookup.php` | Search all guards; assign to agencies |
| `view-guard-details` | Guard Details | `dashboard-view-guard-details.php` | Full guard view with assign/rate options |
| `unassigned-guards` | Unassigned Guards | `dashboard-unassigned-guards.php` | Guards not linked to any agency |
| `list-agencies` | Agencies | `dashboard-list-agencies.php` | Directory of all agencies |
| `view-agency-details` | Agency Details | `dashboard-view-agency-details.php` | Full agency profile |
| `flagged-reviews` | Flagged Reviews | `dashboard-pending-reviews.php` | Moderate guard-disputed reviews |
| `view-review` | Review Detail | `dashboard-view-review.php` | Single review moderation view |
| `pending-certificates` | Pending Documents | `dashboard-pending-certificates.php` | Approve/reject guard & agency uploads |
| `staff-messages` | Messages | `dashboard-messages.php` | Staff messaging hub |
| `staff-job-postings` | Job Postings | `staff-job-postings.php` | Network-wide job management |
| `staff-job-submissions` | Applications | `staff-job-submissions.php` | View all job applications |
| `staff-documents` | Documents | `dashboard-pending-documents.php` | Staff-owned document management |
| `edit-staff-document` | Edit Document | *(inline handler)* | Edit a staff document |
| `assign-guard` | Assign Guard | *(POST handler)* | Direct guard-to-agency assignment |

!!! info "Audit Logs"
    A template file `dashboard-audit-logs.php` exists but is not currently wired into the staff screen router.

## Shared Template

| File | Purpose |
|------|---------|
| `templates/cpso-dashboard-template.php` | Minimal page wrapper for all dashboards |
| `templates/dashboard-pmp-content.php` | Embeds PMPro membership pages inside agency dashboard |
| `templates/partials/guard-rating-breakdown.php` | Reusable star-rating breakdown component |
