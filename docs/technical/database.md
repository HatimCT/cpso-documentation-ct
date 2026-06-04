# Database Tables

All custom tables are created by `CPSO_Security_Plugin::create_custom_tables()` in `includes/class-cpso-plugin.php` on plugin activation.

Table names use the WordPress prefix (typically `wp_`).

## Core Tables

### wp_cpso_reviews

Quarterly performance reviews submitted by agencies for guards.

| Column | Type | Description |
|--------|------|-------------|
| `review_id` | BIGINT | Primary key |
| `reviewee_id` | BIGINT | Guard user ID being reviewed |
| `reviewee_type` | VARCHAR(20) | User type (e.g. `guard`) |
| `reviewer_id` | BIGINT | Agency user ID submitting review |
| `reviewer_type` | VARCHAR(20) | User type (e.g. `agency`) |
| `review_quarter` | TINYINT | Quarter number (1–4) |
| `review_year` | SMALLINT | Review year |
| `general_comment` | TEXT | Overall review comment |
| `overall_score` | DECIMAL(3,2) | Weighted average score (1.00–5.00) |
| `review_status` | VARCHAR(20) | `pending`, `active`, `flagged`, `rejected` |
| `flagged_by_reviewee` | TINYINT(1) | 1 if guard flagged this review |
| `reviewee_flag_comment` | TEXT | Guard's reason for flagging |
| `moderator_id` | BIGINT | Staff user who moderated |
| `moderated_at` | TIMESTAMP | Moderation timestamp |
| `moderation_comment` | TEXT | Staff moderation note |
| `entered_by_admin_id` | BIGINT | Admin who entered on behalf of agency |
| `created_at` | TIMESTAMP | Creation timestamp |
| `updated_at` | TIMESTAMP | Last update timestamp |

### wp_cpso_review_criteria

Individual criterion scores within a review.

| Column | Type | Description |
|--------|------|-------------|
| `review_criteria_id` | BIGINT | Primary key |
| `review_id` | BIGINT | FK to `cpso_reviews` |
| `criteria_key` | VARCHAR(50) | e.g. `trustworthiness`, `reliability` |
| `rating` | TINYINT | Score 1–5 |
| `comment` | TEXT | Optional per-criterion comment |

### wp_cpso_docs

Unified table for all guard and agency document/certificate uploads.

| Column | Type | Description |
|--------|------|-------------|
| `cert_id` | BIGINT | Primary key |
| `cert_type` | VARCHAR(100) | Document type identifier |
| `user_id` | BIGINT | Owner WordPress user ID |
| `cert_name` | VARCHAR(200) | Display name |
| `cert_url` | TEXT | Cloudinary URL |
| `expiry_date` | DATE | Expiration date |
| `status` | INT | 0=pending, 1=approved, 2=rejected |
| `rejection_reason` | TEXT | Staff rejection note |
| `form_type` | VARCHAR(100) | Form category |
| `license_type` | VARCHAR(50) | License type |
| `license_number` | VARCHAR(50) | License number |
| `county/city/state/zip_code` | VARCHAR(50) | Address fields |
| `created_at` | DATETIME | Upload timestamp |

### wp_cpso_admin_documents

Staff/admin-owned documents (separate from guard/agency uploads).

| Column | Type | Description |
|--------|------|-------------|
| `document_id` | BIGINT | Primary key |
| `document_type` | VARCHAR(100) | Document type |
| `user_id` | BIGINT | Staff user ID |
| `document_name` | VARCHAR(200) | Display name |
| `document_url` | TEXT | File URL |
| `expiry_date` | DATE | Expiration date |
| `created_at` | DATETIME | Upload timestamp |

### wp_cpso_mapping_requests

Guard-to-agency mapping request tracking.

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT | Primary key |
| `guard_id` | BIGINT | Guard WordPress user ID |
| `agency_id` | BIGINT | Agency WordPress user ID |
| `status` | VARCHAR(20) | `pending`, `accepted`, `declined`, `unassigned` |
| `created_at` | TIMESTAMP | Request timestamp |
| `updated_at` | TIMESTAMP | Last status change |

### wp_cpso_messages

In-app messaging between users.

| Column | Type | Description |
|--------|------|-------------|
| `message_id` | BIGINT | Primary key |
| `sender_id` | BIGINT | Sender WordPress user ID |
| `receiver_id` | BIGINT | Receiver WordPress user ID |
| `message` | TEXT | Message body |
| `is_read` | TINYINT(1) | Read status |
| `created_at` | TIMESTAMP | Send timestamp |

### wp_cpso_csv_guards

External guard records imported from the California BSIS registry CSV.

| Column | Type | Description |
|--------|------|-------------|
| `id` | BIGINT | Primary key |
| `first_name` | VARCHAR | Guard first name |
| `last_name` | VARCHAR | Guard last name |
| `guard_card_number` | VARCHAR | BSIS guard card number |
| `license_status` | VARCHAR | Active/expired/etc. |
| `expiry_date` | DATE | License expiry |
| *(additional BSIS fields)* | — | Address, county, etc. |

Imported via the admin CSV import tool in `ct-theme/functions.php`.

### wp_cpso_audit_logs

JSON audit trail for sensitive actions (review moderation, etc.).

| Column | Type | Description |
|--------|------|-------------|
| `log_id` | BIGINT | Primary key |
| `action` | VARCHAR(100) | Action identifier |
| `user_id` | BIGINT | Acting user ID |
| `user_type` | VARCHAR(20) | Acting user type |
| `object_id` | BIGINT | Related object ID |
| `object_type` | VARCHAR(50) | Related object type |
| `details` | JSON | Action details payload |
| `ip_address` | VARCHAR(45) | User IP |
| `user_agent` | TEXT | Browser user agent |
| `created_at` | TIMESTAMP | Log timestamp |

## Notification Tables

| Table | Purpose |
|-------|---------|
| `wp_cpso_guard_notifications` | Legacy guard notification store |
| `wp_cpso_agency_in_app_notifications` | Agency in-app alerts |
| `wp_cpso_reviews_notifications` | Guard review alerts |
| `wp_cpso_flagged_reviews_notifications` | Staff flagged-review alerts |
| `wp_cpso_guard_certificates_expiry_notifications` | Guard cert expiry alerts |
| `wp_cpso_agency_certificates_expiry_notifications` | Agency cert expiry alerts |
| `wp_cpso_review_certificate_notifications` | Staff pending cert/doc review alerts |

## Third-Party Tables Used

| Plugin | Tables | Purpose |
|--------|--------|---------|
| PMPro | `wp_pmpro_memberships_users` | Active membership levels |
| PMPro Group Accounts | `wp_pmprogroupacct_groups`, `wp_pmprogroupacct_group_members` | Agency guard seat management |
| LearnDash | `wp_learndash_user_activity` | Course progress tracking |
| WP Job Manager | `wp_posts` (post_type=`job_listing`) | Job postings |

## Migrations

The plugin includes a one-time migration to convert monthly reviews to quarterly:

**Method:** `CPSO_Security_Plugin::migrate_reviews_to_quarterly()`

Legacy separate agency cert/doc tables (`cpso_agency_certificates`, `cpso_agency_documents`) were created during development and subsequently dropped in favor of the unified `cpso_docs` table.
