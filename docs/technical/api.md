# REST API

CPSO exposes a custom WordPress REST API namespace for document management and guard creation.

**Namespace:** `cpso/v1`  
**Base URL:** `https://www.cpsousa.com/wp-json/cpso/v1/`

Registered in `includes/class-cpso-plugin.php` → `register_cpso_rest_routes()`.

## Endpoints

### POST /agency/create_guard

Create a new guard account from the agency dashboard.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `first_name` | string | Yes | Guard first name |
| `last_name` | string | Yes | Guard last name |
| `email` | string | Yes | Guard email address |
| `username` | string | No | Auto-generated if omitted |

**Auth:** Agency role + active PMPro subscription  
**Permission check:** `agency_permissions_check()`  
**Handler:** `handle_agency_create_guard_request()`

---

### POST /edit-guard-cert

Upload or update a guard certificate/document.

**Auth:** Logged-in user  
**Handler:** `CPSO_Security_Plugin_Guard::cpso_handle_guard_cert_request()`

Accepts multipart file upload. Files are sent to Cloudinary; metadata saved to `wp_cpso_docs`.

---

### POST /edit-agency-documents

Upload or update an agency compliance document.

**Auth:** Logged-in user  
**Handler:** `CPSO_Security_Plugin_Agency::cpso_handle_agency_docs_request()`

---

### POST /edit-agency-cert

Upload or update an agency certificate.

**Auth:** Logged-in user  
**Handler:** `CPSO_Security_Plugin_Agency::cpso_handle_agency_cert_request()`

---

### POST /delete-guard-cert

Delete a guard certificate.

**Auth:** Logged-in user  
**Handler:** `handle_delete_guard_cert()`

Also removes the file from Cloudinary.

---

### POST /delete-agency-cert

Delete an agency certificate.

**Auth:** Logged-in user  
**Handler:** `handle_delete_agency_cert()`

---

### POST /delete-agency-document

Delete an agency document.

**Auth:** Logged-in user  
**Handler:** `handle_delete_agency_document()`

---

### POST /edit-staff-document

Upload or update a staff/admin document.

**Auth:** Logged-in user (staff)  
**Handler:** `handle_staff_edit_document_request()`

## AJAX Endpoints (admin-ajax.php)

These are not REST endpoints but are the primary API for dashboard interactivity. All registered in `includes/class-cpso-plugin.php`.

### Search
| Action | Handler Class |
|--------|--------------|
| `cpso_search_public_api` | `CPSO_Security_Plugin` |
| `cpso_search_guards_agency` | `CPSO_Security_Plugin_Agency` |
| `cpso_search_guards_staff` | `CPSO_Security_Plugin_Staff` |

### Messaging
| Action | Handler Class |
|--------|--------------|
| `cpso_guard_send_message` | `CPSO_Security_Plugin_Guard` |
| `cpso_agency_send_message` | `CPSO_Security_Plugin_Agency` |
| `cpso_staff_send_message` | `CPSO_Security_Plugin_Staff` |
| `cpso_get_guard_messages` | `CPSO_Security_Plugin_Guard` |
| `cpso_get_agency_messages` | `CPSO_Security_Plugin_Agency` |
| `cpso_get_staff_messages` | `CPSO_Security_Plugin_Staff` |
| `cpso_get_agency_recipients` | `CPSO_Security_Plugin_Agency` |
| `cpso_get_staff_recipients` | `CPSO_Security_Plugin_Staff` |

### Notifications
| Action | Handler Class |
|--------|--------------|
| `cpso_get_agency_in_app_notifications` | `CPSO_Security_Plugin_Agency` |
| `cpso_get_guards_in_app_notifications` | `CPSO_Security_Plugin_Guard` |
| `cpso_get_staff_reviews_notifications` | `CPSO_Security_Plugin_Staff` |
| `cpso_update_pending_certificate_status` | `CPSO_Security_Plugin_Staff` |
| `cpso_update_pending_document_status` | `CPSO_Security_Plugin_Staff` |
| `cpso_update_is_read_notification_status` | `CPSO_Security_Plugin_Staff` |
| `cpso_update_agency_is_read_notification_status` | `CPSO_Security_Plugin_Agency` |
| `cpso_update_guard_is_read_notification_status` | `CPSO_Security_Plugin_Guard` |

### Read Status (Messages)
| Action | Handler Class |
|--------|--------------|
| `cpso_update_guard_is_read` | `CPSO_Security_Plugin_Guard` |
| `cpso_update_agency_is_read` | `CPSO_Security_Plugin_Agency` |
| `cpso_update_staff_is_read` | `CPSO_Security_Plugin_Staff` |

## Admin POST Handlers (Form Submissions)

These handle traditional form POST submissions (not AJAX/REST):

| Action Hook | Handler |
|------------|---------|
| `admin_post_cpso_agency_create_guard` | `_process_create_guard_submission()` |
| `admin_post_cpso_map_guard_to_agency` | `cpso_process_map_guard_to_agency()` |
| `admin_post_cpso_request_staff_to_map_guard` | `cpso_process_request_staff_to_map_guard()` |
| `admin_post_review_mapping_request` | `review_agency_mapping_request()` |
| `admin_post_cpso_guard_profile_update` | `handle_guard_profile_update()` |
| `admin_post_cpso_agency_profile_update` | `handle_agency_profile_update()` |
| `admin_post_cpso_staff_profile_update` | `handle_staff_profile_update()` |
| `admin_post_cpso_staff_create_guard` | `handle_staff_create_guard()` |
| `admin_post_cpso_staff_assign_guard` | `handle_staff_assign_guard()` |
| `admin_post_cpso_guard_work_exp_update` | `handle_guard_work_exp_update()` |
| `admin_post_cpso_agency_rate_guard` | Agency review submission |
| `admin_post_cpso_guard_flag_review` | Guard review flagging |

## Authentication

- REST endpoints use WordPress cookie authentication for logged-in users.
- AJAX endpoints use WordPress nonces for CSRF protection.
- Agency REST endpoints additionally verify PMPro subscription status.
