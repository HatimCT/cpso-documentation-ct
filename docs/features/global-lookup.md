# Global Guard Lookup

Global Lookup allows users to search for security guards across the entire CPSO network — including both registered members and guards imported from the California BSIS (Bureau of Security and Investigative Services) registry.

## Where It Appears

| Location | Who Can Use It | Template |
|----------|---------------|----------|
| CPSO Homepage | Anyone (public) | `templates/homepage/global-lookup.php` |
| Agency Dashboard → Global Lookup | Logged-in agencies | `templates/agency/dashboard-global-lookup.php` |
| Staff Dashboard → Global Lookup | CPSO staff | `templates/staff/dashboard-global-lookup.php` |

**Shortcode:** `[cpso_homepage_global_lookup]`

## Search Fields

Users can search by:

- **Guard Card Number (GCN)**
- **First Name**
- **Last Name**

Results display the guard's name, guard card number (not username), license status, and a link to view full details.

!!! note "Guard Card Number Display"
    As of the completed enhancement *"Replace Username on Global Lookup with Guard Card Number"*, search results show the Guard Card Number instead of the WordPress username.

## Two Data Sources

```mermaid
flowchart LR
    Search[User Search Query] --> Plugin[CPSO Plugin]
    Plugin --> Internal[InternalGuardProvider]
    Plugin --> External[ExternalGuardProvider]
    Internal --> WPUsers[(WordPress guard users)]
    External --> CSV[(cpso_csv_guards table)]
    Internal --> Result[Combined Results]
    External --> Result
```

### Internal Guards (Registered Members)
Guards who have created a CPSO account. Profile data comes from WordPress user meta (guard card number, address, expiry date, photo, etc.).

**Provider:** `includes/Providers/InternalGuardProvider.php`  
**Result object:** `includes/Classes/InternalGuardResult.php`

!!! warning "Profile Completeness"
    For internal guards, fields like Guard Card Number, expiry date, and address only display if the guard has updated their CPSO profile. Incomplete profiles may show missing fields.

### External Guards (BSIS Registry)
Guards imported from the California BSIS public registry via CSV. These are guards who may not yet have a CPSO account but exist in the state licensing database.

**Provider:** `includes/Providers/ExternalGuardProvider.php`  
**Result object:** `includes/Classes/ExternalGuardResult.php`  
**Data table:** `wp_cpso_csv_guards`

External guard data is imported via an admin tool in the theme (`ct-theme/functions.php` → Guard CSV Import admin page).

## Public Homepage BSIS Search

The public-facing Global Lookup on the homepage was added as an urgent client request. It allows anyone visiting cpsousa.com to verify a guard's licensing status without logging in.

**Completed task:** *"[URGENT]: BSIS Search on https://www.cpsousa.com/"*

## Agency Global Lookup Details

When an agency finds a guard via Global Lookup, they land on `dashboard-global-lookup-details.php`. From here they can:

- View the guard's profile, certifications, and ratings (visibility rules apply)
- Request to map the guard to their company
- See the guard's subscription status label

**Visibility rules for certificates/documents:**
- Agencies can view guard certificates for guards mapped to them
- For unmapped guards, certificate visibility is restricted
- Completed enhancement: *"Allow for Agencies to view Guard's certificates/documents Internal and Global Lookup"*

## AJAX Endpoints

| Action | Handler | Used By |
|--------|---------|---------|
| `cpso_search_public_api` | `CPSO_Security_Plugin::cpso_search_public_api()` | Homepage (public) |
| `cpso_search_guards_agency` | `CPSO_Security_Plugin_Agency::cpso_search_guards_agency()` | Agency dashboard |
| `cpso_search_guards_staff` | `CPSO_Security_Plugin_Staff::cpso_search_guards_staff()` | Staff dashboard |

## Key Files

| File | Role |
|------|------|
| `includes/Providers/InternalGuardProvider.php` | Queries WordPress guard users |
| `includes/Providers/ExternalGuardProvider.php` | Queries BSIS CSV import table |
| `includes/Classes/InternalGuardResult.php` | Normalizes internal guard data for display |
| `includes/Classes/ExternalGuardResult.php` | Normalizes external guard data for display |
| `templates/homepage/global-lookup.php` | Public search UI |
| `templates/agency/dashboard-global-lookup.php` | Agency search UI |
| `templates/staff/dashboard-global-lookup.php` | Staff search UI |
| `public/js/cpso-public.js` | Frontend search AJAX calls |
