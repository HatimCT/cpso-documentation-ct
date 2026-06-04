# Original Scope of Work

This page summarizes the original development scope agreed upon for the CPSO website platform, as documented in the [Basecamp SCOPE OF WORK message](https://app.basecamp.com/3140673/buckets/40828316/messages/8265269093).

**Client:** PERALTA MANAGEMENT CO, LLC DBA California Private Security Organization  
**Developer:** Coalition Technologies  
**Project start:** January 28, 2025

---

## Discovery Phase

- Delivery and review of design and development briefs
- Project kickoff meeting
- Sitemap creation with 1 round of revision
- Recommendation of 3 WordPress themes for client selection

## Design Phase

- Brand guide (fonts, colors, stylistic elements) with 2 rounds of revision
- Custom desktop mockups for: home page, category page, product page, static informational page, blog list page, blog post page (2 rounds of revision each)
- Website banners and graphic images

## Development Phase — Core Platform Features

The following custom features were scoped and implemented:

### Membership & Subscriptions
- **MemberPress/PMPro plugin setup** — member profiles, subscription platform, payment gateway
- **Dynamic tiered subscription model** — subscription tiers based on number of employees/guards in an organization

### Custom Dashboards
- **Guard dashboard** — upload certifications, GCN (Guard Card Number), edit profile characteristics
- **Security Company (Agency) dashboard** — update profiles, upload documentation, apply for preferred certification partnership status
- **CPSO Admin (Staff) dashboard** — monitor and approve agency/guard applications, manage user profiles without WordPress admin access

### Guard–Agency Mapping
- Functionality to associate guards with a security company
- Permission-based access: guards belong to one company at a time

### Report & Review System
- Admin dashboard for security companies to track and review staff under specific criteria
- Quarterly performance reviews pushed to staff and agency operations
- Guards can flag reviews for investigation
- Guards can report/flag reviews from employers
- Work experience backlog for guards to populate pre-platform employment history

### Security Training
- MemberPress Courses / LearnDash integration for online courses with integrated course creator

### Calendly Integration
- Guards can add Calendly URLs to their profile pages for appointment booking

### Messaging
- In-application messaging system (custom-built; originally scoped as Shamim's plugin)

### Notifications
- Quarterly review reminders for agencies
- Notifications when a guard flags a review
- Read/unread notification status tracking in database

### Role-Based Permissions
- Custom WordPress roles and capabilities restricting access by user type

### E-Commerce (WooCommerce)
- WooCommerce shopping cart
- Branded checkout experience
- Product thumbnail galleries and zoom
- Customer reviews and ratings
- Discount codes, tiered pricing, coupon codes
- Gift certificates
- Google Analytics ecommerce
- SSL certificate
- Domestic and international shipping (1 method each)
- Payment gateways (max 2 methods)
- Up to 3 product options/attribute sets

### Other
- Responsive/mobile design
- SEO-friendly blog
- Social media linking
- Email marketing service integration
- CMS-controlled navigation
- Up to 6 static page templates populated with content

---

## Scope vs. Implementation Notes

| Scoped Item | Implementation Status | Notes |
|------------|----------------------|-------|
| MemberPress setup | ✅ Implemented (PMPro) | Migrated from MemberPress to Paid Memberships Pro |
| Guard dashboard | ✅ Complete | Full feature set with post-launch enhancements |
| Agency dashboard | ✅ Complete | Includes global lookup, mapping, ratings |
| Staff/Admin dashboard | ✅ Complete | Document review, review moderation, global lookup |
| Guard–agency mapping | ✅ Complete | PMPro Group Accounts + mapping requests table |
| Quarterly reviews | ✅ Complete | Weighted scoring added post-launch |
| LearnDash training | ✅ Complete | Course assignment, cert display |
| Calendly integration | ⚠️ Partial | Profile field exists; full native booking TBD |
| Messaging | ✅ Complete | Custom-built messaging system |
| Notifications | ✅ Complete | Email + in-app with read/unread tracking |
| Role-based permissions | ✅ Complete | guard, security_company, staff roles |
| WooCommerce store | ✅ Complete | Standard WooCommerce implementation |
| BSIS guard registry | ✅ Complete | Added post-launch as quote request |
| Public global lookup | ✅ Complete | Added post-launch as urgent request |
| Document verification workflow | ✅ Complete | Added post-launch as quote request |

---

## Third-Party Software (Client Responsibility)

The following third-party plugins/services require separate licensing and recurring fees paid by the client:

- Paid Memberships Pro (+ Group Accounts add-on)
- LearnDash LMS
- WP Job Manager
- Cloudinary (file storage CDN)
- WooCommerce payment gateway fees
- Calendly (if used)

*These costs are not included in the development scope.*
