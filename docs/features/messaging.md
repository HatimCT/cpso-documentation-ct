# Messaging

CPSO includes a built-in messaging system allowing guards, agencies, and staff to communicate directly within the platform — without relying on external email for routine correspondence.

## Overview

Messages are stored in the `wp_cpso_messages` database table. The messaging UI is accessible from each role's dashboard (sidebar links are currently commented out in some roles but the functionality is fully implemented).

## Who Can Message Whom

| Sender | Can Message |
|--------|------------|
| Guard | Agencies, CPSO Staff |
| Agency | Guards (mapped), CPSO Staff |
| Staff | Guards, Agencies |

## Messaging Screens

| Role | Screen | Template |
|------|--------|----------|
| Guard | `/dashboard/guard/?screen=guard-messages` | `templates/guard/dashboard-messages.php` |
| Agency | `/dashboard/agency/?screen=agency-messages` | `templates/agency/dashboard-messages.php` |
| Staff | `/dashboard/staff/?screen=staff-messages` | `templates/staff/dashboard-messages.php` |

## How It Works

1. User opens the Messages screen and selects a recipient (or starts a new conversation).
2. Messages are sent via AJAX without a page reload.
3. Unread messages trigger in-app notification badges.
4. On the **first message** in a new conversation, the recipient receives an email notification.
5. Users can mark messages as read individually or clear all notifications.

## AJAX Endpoints

### Sending Messages
| Action | Handler |
|--------|---------|
| `cpso_guard_send_message` | `CPSO_Security_Plugin_Guard::cpso_guard_send_message()` |
| `cpso_agency_send_message` | `CPSO_Security_Plugin_Agency::cpso_agency_send_message()` |
| `cpso_staff_send_message` | `CPSO_Security_Plugin_Staff::cpso_staff_send_message()` |

### Fetching Messages & Recipients
| Action | Handler |
|--------|---------|
| `cpso_get_guard_messages` | Guard inbox |
| `cpso_get_agency_messages` | Agency inbox |
| `cpso_get_staff_messages` | Staff inbox |
| `cpso_get_agency_recipients` | Agency recipient list |
| `cpso_get_staff_recipients` | Staff recipient list |

### Read Status
| Action | Handler |
|--------|---------|
| `cpso_update_guard_is_read` | Mark guard messages read |
| `cpso_update_agency_is_read` | Mark agency messages read |
| `cpso_update_staff_is_read` | Mark staff messages read |

### Notification Management
| Action | Handler |
|--------|---------|
| `cpso_guard_clear_notifications` | Clear all guard notifications |
| `cpso_agency_clear_notifications` | Clear all agency notifications |
| `cpso_staff_clear_notifications` | Clear all staff notifications |
| `cpso_delete_selected_notification` | Delete individual notification |

## Database

**Table:** `wp_cpso_messages`

| Column | Description |
|--------|-------------|
| `message_id` | Primary key |
| `sender_id` | WordPress user ID of sender |
| `receiver_id` | WordPress user ID of receiver |
| `message` | Message body |
| `is_read` | Read status (0/1) |
| `created_at` | Timestamp |

## Original Scope

Messaging was listed in the original Scope of Work as *"Implement messaging functionality"* using Shamim's plugin. The final implementation uses a custom-built messaging system integrated directly into the CPSO plugin.

**Completed task:** *"Implement messaging functionality"*

## Key Files

| File | Role |
|------|------|
| `includes/class-cpso-guard.php` | Guard messaging handlers |
| `includes/class-cpso-agency.php` | Agency messaging handlers |
| `includes/class-cpso-staff.php` | Staff messaging handlers |
| `includes/class-cpso-plugin.php` | AJAX hook registration, `cpso_send_notification()` helper |
| `public/js/cpso-public.js` | Frontend messaging UI logic |
| `templates/guard/dashboard-messages.php` | Guard messaging UI |
| `templates/agency/dashboard-messages.php` | Agency messaging UI |
| `templates/staff/dashboard-messages.php` | Staff messaging UI |
