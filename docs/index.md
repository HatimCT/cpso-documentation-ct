# CPSO Platform Documentation

Welcome to the official documentation for the **California Private Security Organization (CPSO)** website platform built by [Coalition Technologies](https://coalitiontechnologies.com).

This site documents what was built, how each feature works, and which parts of the codebase power each capability. It is intended for CPSO staff, agency administrators, and technical stakeholders.

## What Is This Platform?

CPSO USA ([cpsousa.com](https://www.cpsousa.com)) is a WordPress-based membership platform that connects three user types:

| Role | Who They Are |
|------|--------------|
| **Guard** | Licensed security officers who maintain profiles, certifications, and training records |
| **Agency** | Security companies that hire, rate, and manage guards |
| **Staff (CPSO Admin)** | CPSO team members who approve documents, moderate reviews, and oversee the network |

The platform is powered by a custom WordPress plugin — **CPSO Security Plugin** — integrated with Paid Memberships Pro (PMPro), LearnDash, WP Job Manager, and Cloudinary.

## Quick Links

| I want to… | Go to |
|------------|-------|
| Understand user roles and login | [User Roles & Access](user-roles.md) |
| See all dashboard screens | [Dashboards](features/dashboards.md) |
| Learn how guard search works | [Global Guard Lookup](features/global-lookup.md) |
| Find which file handles a feature | [File & Code Map](technical/file-reference.md) |
| See what was originally scoped | [Original Scope of Work](project/scope-of-work.md) |
| See post-launch enhancements | [Completed Enhancements](project/completed-tasks.md) |

## Dashboard URLs

After logging in, users are redirected to their role-specific dashboard:

| Role | URL |
|------|-----|
| Guard | `/dashboard/guard/` |
| Agency | `/dashboard/agency/` |
| Staff | `/dashboard/staff/` |

Each dashboard uses a `?screen=` query parameter to navigate between sections (e.g. `/dashboard/agency/?screen=global-lookup`).

## Technology Stack

```mermaid
flowchart LR
    WP[WordPress] --> Plugin[CPSO Security Plugin]
    Plugin --> PMPro[Paid Memberships Pro]
    Plugin --> LD[LearnDash]
    Plugin --> WPJM[WP Job Manager]
    Plugin --> Cloudinary[Cloudinary CDN]
    Theme[ct-theme] --> Plugin
```

## Documentation Maintenance

This documentation was generated from the [Basecamp project](https://app.basecamp.com/3140673/projects/40828316) scope of work, completed task history, and a full review of the codebase.

To rebuild the static site locally:

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.
