# Documents & Certificates

Guards and agencies upload compliance documents and professional certificates through their dashboards. CPSO staff reviews and approves required uploads before they appear on profiles.

## Overview

All guard and agency uploads are stored in a unified table: **`wp_cpso_docs`**.

Documents are uploaded to **Cloudinary** CDN. The plugin stores the Cloudinary URL and metadata in the database.

## Document Status Workflow

```mermaid
stateDiagram-v2
    [*] --> Pending: User uploads document
    Pending --> Approved: Staff approves
    Pending --> Rejected: Staff rejects (with reason)
    Rejected --> Pending: User resubmits
    Approved --> [*]
```

| Status | Meaning | Visible on Profile |
|--------|---------|-------------------|
| Pending (0) | Awaiting staff review | Shows "Pending for Review" badge |
| Approved (1) | Verified by CPSO staff | Shows normally |
| Rejected (2) | Rejected — resubmission needed | Shows rejection reason; user can re-upload |

!!! note "Rejected Documents Stay Visible"
    When staff rejects a document, it does **not** disappear from the list. The user sees the rejection reason and can resubmit.

## Guard Documents

**Screen:** `/dashboard/guard/?screen=guard-certs-dashboard`  
**Label:** "My Documents" *(renamed from "My Certifications" per client request)*

Guards can upload:
- Guard Card (GCN) and license documents
- Professional certifications
- Resume *(added as quote request enhancement)*
- Other required compliance documents

**Template:** `templates/guard/guard-certs-dashboard.php`  
**Handler:** `CPSO_Security_Plugin_Guard::cpso_handle_guard_cert_request()` (REST)

### BSIS GCN Verification

When a guard's Guard Card Number is verified via the BSIS API, the upload button for the GCN license document is hidden — the system auto-populates license data from BSIS.

**Completed task:** *"Remove Upload Button for Licenses if Verifying GCN via BSIS"*

## Agency Documents

Agencies manage two separate upload areas:

| Screen | Template | Purpose |
|--------|----------|---------|
| `agency-documents-dashboard` | `agency-documents-dashboard.php` | Compliance documents |
| `agency-certs-dashboard` | `agency-certs-dashboard.php` | Professional certifications |

**Handler:** `CPSO_Security_Plugin_Agency::cpso_handle_agency_docs_request()` / `cpso_handle_agency_cert_request()` (REST)

## Staff Review Queue

CPSO staff reviews all pending uploads from a dedicated screen:

**Screen:** `/dashboard/staff/?screen=pending-certificates`  
**Template:** `templates/staff/dashboard-pending-certificates.php`

Staff can:
- View the uploaded document
- **Approve** — user receives approval email notification
- **Reject** — enter a rejection reason; user receives rejection email with resubmission instructions

**AJAX handlers:**
- `cpso_update_pending_certificate_status` → `CPSO_Security_Plugin_Staff`
- `cpso_update_pending_document_status` → `CPSO_Security_Plugin_Staff`

## Certificate Expiry Notifications

Daily cron jobs check for certificates expiring soon and send email alerts:

| Cron Event | Recipient | Template |
|-----------|-----------|----------|
| `cpso_guard_certificate_expiry_event` | Guard | `templates/guard/email-template-cert-expiry-notification.php` |
| `cpso_agency_certificate_expiry_event` | Agency | `templates/agency/email-template-cert-expiry-notification.php` |

## Agency View of Guard Certificates

Agencies can view certificates and documents for guards in both Internal Lookup and Global Lookup detail pages.

**Completed task:** *"Allow for Agencies to view Guard's certificates/documents Internal and Global Lookup"*

## Course Certifications & Mapping

LearnDash course completion certificates display on guard profiles based on their agency mapping status.

**Completed task:** *"Course Certifications Displaying Depending on Mapping"*

## LearnDash Certificate Customization

LearnDash course completion certificates include the CPSO client signature and CPSO license number.

**Completed task:** *"Add Client Signature and CPSO License # to Certificates"*

## REST API Endpoints

| Method | Route | Handler |
|--------|-------|---------|
| POST | `/wp-json/cpso/v1/edit-guard-cert` | Guard cert upload/edit |
| POST | `/wp-json/cpso/v1/edit-agency-documents` | Agency document upload |
| POST | `/wp-json/cpso/v1/edit-agency-cert` | Agency cert upload |
| POST | `/wp-json/cpso/v1/delete-guard-cert` | Delete guard cert |
| POST | `/wp-json/cpso/v1/delete-agency-cert` | Delete agency cert |
| POST | `/wp-json/cpso/v1/delete-agency-document` | Delete agency document |
| POST | `/wp-json/cpso/v1/edit-staff-document` | Staff document edit |

## Email Notifications

| Event | Template |
|-------|----------|
| Document uploaded (pending) | `templates/staff/email-pending-certificates-template.php` |
| Document uploaded (pending) | `templates/staff/email-pending-document-template.php` |
| Certificate approved | `templates/staff/email-certificate-review-accepted-template.php` |
| Certificate rejected | `templates/staff/email-certificate-review-rejected-template.php` |
| Document approved | `templates/staff/email-document-review-accepted-template.php` |
| Document rejected | `templates/staff/email-document-review-rejected-template.php` |
| Cert expiring soon (guard) | `templates/guard/email-template-cert-expiry-notification.php` |
| Cert expiring soon (agency) | `templates/agency/email-template-cert-expiry-notification.php` |

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-guard.php` | Guard upload handlers |
| `includes/class-cpso-agency.php` | Agency upload handlers |
| `includes/class-cpso-staff.php` | Staff review/approve/reject logic |
| `includes/download-proxy.php` | Secure document download proxy |
| `templates/guard/guard-certs-dashboard.php` | Guard upload UI |
| `templates/staff/dashboard-pending-certificates.php` | Staff review queue |
| `includes/class-cpso-plugin.php` | REST route registration |

## Database

All uploads stored in **`wp_cpso_docs`**:

| Column | Description |
|--------|-------------|
| `cert_id` | Primary key |
| `cert_type` | Document type identifier |
| `user_id` | Owner WordPress user ID |
| `cert_name` | Display name |
| `cert_url` | Cloudinary URL |
| `expiry_date` | Expiration date |
| `status` | 0=pending, 1=approved, 2=rejected |
| `rejection_reason` | Staff rejection note |
| `form_type` | Form category |
| `license_type/number/county/city/state/zip_code` | License metadata fields |

Staff documents are stored separately in **`wp_cpso_admin_documents`**.
