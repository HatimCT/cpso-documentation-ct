# Completed Enhancements

This page lists all completed development tasks from the [Basecamp project](https://app.basecamp.com/3140673/projects/40828316), beyond the original scope of work. These represent post-launch feature requests, bug fixes, and quote-request implementations delivered to the client.

---

## Platform Core (Original Scope Delivery)

| Task | Description |
|------|-------------|
| Implement messaging functionality | Custom in-app messaging between guards, agencies, and staff |
| Agency Feature Request / Bug Report | Various agency dashboard fixes from client feedback |

---

## Quote Request Features (Completed)

| Task | Feature Delivered |
|------|------------------|
| [QUOTE REQUEST]: Guard/Agency License Verification | Staff document review queue; pending/approved/rejected workflow; email notifications |
| [QUOTE REQUEST]: Automated Script to Input Guard Information from BSIS to CPSO | Admin CSV import tool syncing BSIS registry to `cpso_csv_guards` table |
| [QUOTE REQUEST]: Add Button to Agency User that Overrides Guard Mapping | Agency override button for guard mapping flow |
| [QUOTE REQUEST]: Add Guard's Subscription Label to Agency Page | Subscription status badge on agency guard list |
| [QUOTE REQUEST]: Resume Upload | Guard resume upload on documents page |
| [QUOTE REQUEST]: Replace Username on Global Lookup with Guard Card Number | Global Lookup shows GCN instead of WP username |

---

## Bug Fixes & Urgent Items (Completed)

| Task | Fix |
|------|-----|
| [URGENT]: BSIS Search on https://www.cpsousa.com/ | Public-facing Global Lookup added to homepage |
| [URGENT]: MemberPress License is expiring in 1 week | Migration from MemberPress to Paid Memberships Pro |
| Public Facing Global Lookup Search Not Working for "Jesus Ruiz" | Search query fix for external/CSV guard records |
| Certificate Notification Issues | Certificate notification delivery bug resolved |

---

## Feature Enhancements (Completed)

| Task | Enhancement |
|------|------------|
| Changes to Rating Functionality | Weighted average scoring for 6 review criteria; configurable weights apply forward-only |
| Allow for Agencies to view Guard's certificates/documents Internal and Global Lookup | Certificate visibility on agency guard detail pages |
| Allowing Admin Users to See Guard Reviews | Staff can view guard reviews from staff dashboard |
| Rename "My Certifications" Page to "My Documents" | Guard sidebar label updated |
| Remove Upload Button for Licenses if Verifying GCN via BSIS | Auto-hide GCN upload when BSIS verification active |
| Course Certifications Displaying Depending on Mapping | LearnDash certs visible based on agency mapping status |
| Update Training Course Durations | LearnDash course duration metadata updated |
| Add Client Signature and CPSO License # to Certificates | LearnDash completion certificates branded with CPSO info |
| Rating Description Field Pop-Up | Criteria description tooltips on agency rating form |
| Remove "Add New Guard" Button from Staff Account | Staff guard creation button removed per client request |
| Resources Page | Resources content page built and linked from navigation |
| Create New Pages and Link to Resources Page | Additional static pages created and linked |
| Add Sample Guard and Agency Accounts | Sample test accounts created for client QA |

---

## Implementation Details for Key Completed Tasks

### Guard/Agency License Verification

**What was built:**
- Pending review badge on uploaded documents
- Staff "Pending Certificates" sidebar page showing all uploads awaiting review
- Approve/Reject actions with email notifications to uploader
- Rejected documents remain visible with rejection reason; user can resubmit
- Approved documents display normally on profiles

**Files:** `templates/staff/dashboard-pending-certificates.php`, `class-cpso-staff.php`

---

### BSIS Global Lookup (Homepage)

**What was built:**
- Public search widget on CPSO homepage
- Searches both registered CPSO members and BSIS CSV import records
- Displays guard name, card number, license status, expiry, address (when available)

**Files:** `templates/homepage/global-lookup.php`, `InternalGuardProvider.php`, `ExternalGuardProvider.php`

---

### Weighted Rating System

**What was built:**
- Six criteria rated 1–5 with configurable weights totaling 100%
- Current weights: Integrity 35%, Reliability 25%, Situational Awareness 15%, Report Writing 10%, Customer Service 10%, Appearance 5%
- Weights stored in code for easy developer updates
- Weight changes apply only to future reviews (historical reviews unchanged)

**Files:** `class-cpso-reviews.php`, `templates/agency/dashboard-rate-guard.php`

---

### BSIS CSV Guard Import

**What was built:**
- WordPress admin page: CPSO Guard Import
- Reads `wp-content/uploads/cpso/guards.csv`
- Batch imports/updates `wp_cpso_csv_guards` table
- Powers external guard results in Global Lookup

**Files:** `ct-theme/functions.php` (admin page handler)

---

## Basecamp Links

All completed tasks can be viewed in the Basecamp project:

**Flex Account Tasks (completed):**  
[https://app.basecamp.com/3140673/buckets/40828316/todolists/9154849569](https://app.basecamp.com/3140673/buckets/40828316/todolists/9154849569)

**Scope of Work message:**  
[https://app.basecamp.com/3140673/buckets/40828316/messages/8265269093](https://app.basecamp.com/3140673/buckets/40828316/messages/8265269093)
