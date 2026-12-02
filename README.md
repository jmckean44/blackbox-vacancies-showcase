# Blackbox Vacancies: custom WordPress plugin

A custom WordPress plugin built for Blackbox Property Management, which manages rental buildings in Hamilton and Brantford, Ontario. The leasing team lists, updates and leases units themselves, and every inquiry is tracked.

**Live:** [blackboxproperties.ca/vacancies](https://blackboxproperties.ca/vacancies/)
**Source:** private client code, available on request. [Get in touch](https://jmckean.ca/#contact) and I'll give you read access.

![Public Vacancies page with location and size filters, unit cards and an inquiry form open](screenshots/plugin-vacancies.webp)

## The problem

The leasing team needed to manage rental listings without a developer, track inquiries and who had replied, and keep exact property addresses private. Outbound email from the site was also being blocked.

## What I built

- **A filterable public Vacancies page** (location and bedroom size), with a per-unit inquiry form, spam protection and branded email notifications to up to three staff inboxes.
- **Listing status that runs the site:** Available, Application pending or Leased. Pending units show a badge and switch off the inquiry button; leased units leave the public page but keep their inquiry history.
- **An inquiry log** with contact tracking (who replied and when, with notes), filters, CSV export and automatic deletion after a set retention period, for privacy compliance.
- **Address privacy:** staff see the exact street address; the public page shows only the area or the street without its house number.
- **A Leasing Staff role** that can manage vacancies, photos and inquiries, with no access to pages, plugins or settings.
- **"Units available" buttons** on the existing Properties page, added with a shortcode, that appear and disappear with availability.
- **Email delivery fixed:** moved sending to an API-based service and set up DKIM and DMARC alongside the client's Microsoft 365.

## Staff screens

| Staff dashboard | Unit editor |
| --- | --- |
| ![Dashboard listing every unit with status, rent, availability and inquiry count](screenshots/plugin-dashboard.webp) | ![Unit editor with listing status, unit details and photos](screenshots/plugin-unit-editor.webp) |

![Inquiry log showing new and contacted inquiries, who replied and when](screenshots/plugin-inquiries.webp)

*Screenshots use sample data.*

## Technical notes

- Built on plain WordPress APIs with no bundled libraries: custom post types for units and inquiries, a custom role and capabilities, a settings page and two shortcodes.
- The public inquiry form deliberately skips WordPress nonces, because cached pages would serve expired ones. Spam is stopped in layers instead: a honeypot, a minimum submission time, a limit of five inquiries per connection per hour, and optional hCaptcha.
- Staff screens and settings are nonce-checked; input is sanitised and output escaped.
- The confirmation email to the applicant leaves out their name and message, so the form can't be used to send spam through the client's domain.
- Retention clean-up runs as a daily scheduled task.

**Stack:** WordPress · PHP · JavaScript · CSS
