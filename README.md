# White label scheduling software: what Cal.com charges per user, what branding removal actually covers, and what a 10-person team really pays (full plan comparison)

Cal.com is free for one user, and $12 per user per month on Teams when billed yearly. Teams is the first plan that removes Cal.com branding and adds round-robin routing. If all you need is a booking page under your own domain, that answers most of the question and you can stop reading after the table below.

If you're a SaaS team embedding scheduling into your own product, or an agency reselling booking to clients, the decision is different. Price per seat, what "white label" actually covers, and whether the API is the product or an add-on all change which tool wins. This page covers both cases with current prices.

## Quick answer

> Most readers should start on **Cal.com Teams at $12 per user per month billed yearly** ($16 month-to-month). It is the cheapest Cal.com plan with branding removal, round-robin and collective events, routing forms and booking insights, and it comes with a 14-day trial. A solo operator who just needs a booking link should stay on the free Individuals plan and pay nothing. 👉 [See the current Cal.com plans and start on Teams](https://refer.cal.com/frvps-hb3z)

## All Cal.com plans, current pricing

| Plan | Price | Billing | What you get | Start |
| --- | --- | --- | --- | --- |
| **Individuals** | $0 | Free, no time limit | 1 user; unlimited event types and calendar connections; Stripe and PayPal payments; workflows and webhooks; Calendly import. The Cal.com logo stays on your booking page | [Start free](https://refer.cal.com/frvps-hb3z) |
| **Teams** | $12 per user/month ($16 monthly) | Yearly billing saves 25%; 14-day trial | Everything in Individuals, plus branding removal, round-robin and collective events, routing forms, booking insights, same-day support | [Start the Teams trial](https://refer.cal.com/frvps-hb3z) |
| **Organizations** | $28 per user/month ($37 monthly) | Yearly; 14-day trial | Teams plus unlimited sub-teams, a yourcompany.cal.com subdomain, SAML SSO, SCIM, SOC 2 and ISO 27001, role-based permissions, US or EU hosting | [Compare Organizations](https://refer.cal.com/frvps-hb3z) |
| **Enterprise** | Custom quote | Annual, through sales | SLA and uptime guarantees, dedicated database, Active Directory and HRIS integrations, dedicated onboarding. On-prem self-hosting is quoted the same way | [Ask for Enterprise pricing](https://refer.cal.com/frvps-hb3z) |

Two things sit outside that table. Cal.com's pricing page points marketplaces and platforms that want scheduling inside their own app to a separate API product from the same team; the four plans above are for using Cal.com itself, which you can build on with API v2. And the free self-hosted path is no longer the same product: the open-source codebase was published separately as Cal.diy, described by reviewers in late 2026 as suited to personal, non-production use. A company that needs Cal.com running in its own infrastructure buys the on-prem route through sales.

## What per-user billing does to a real team

Three vendors, three billing models, and the same phrase "from $9 a month" producing totals that differ by more than ten times at ten seats.

| Team size | Cal.com Teams (yearly) | Sprintful Basic (yearly) | Sprintful Pro (yearly) | SuperSaaS (per account) |
| --- | --- | --- | --- | --- |
| 3 users | $432 | $270 | $570 | $108 |
| 6 users | $864 | $540 | $1,140 | $108 |
| 10 users | $1,440 | $900 | $1,900 | $108 |

Sprintful charges $90, $190 or $490 per user per year across Basic, Pro and Business, and states plainly that only your users pay, not the people booking. SuperSaaS starts paid plans at $9 a month for the whole account, with unlimited schedules and unlimited users, so a 10-person team pays the same as a solo operator. Cal.com bills per active user.

None of these models is wrong, but they reward different shapes of business. A scheduling-heavy team where everyone books daily gets more from per-seat pricing than a company where 30 people need a login twice a quarter purely to be routed to the one person who handles bookings. Before comparing headline numbers, count how many people will actually hold an account, not how many people work at the company.

The jump that catches teams out is Teams to Organizations. At 10 users, $12 becomes $28 and the annual bill goes from $1,440 to $3,360. That extra money buys SSO, SCIM, sub-teams and compliance paperwork. If your buyer is an IT department, it's the plan you'll end up on. If your buyer is yourself, it isn't.

## How far does the white label actually go?

White label covers three layers: the booking URL, the page itself, and the messages that leave your account afterwards. A custom domain is one of those three, which is why "we support custom domains" tells you almost nothing on its own.

| Layer | Cal.com | Sprintful | SuperSaaS |
| --- | --- | --- | --- |
| Booking page on your domain | Blog states custom domain support; the plan table lists a yourcompany.cal.com subdomain at Organizations. Confirm the exact plan | Yes on every plan, via a CNAME record | Yes, custom domain name |
| Your logo and colors | Yes, branding removal from Teams up | Yes on every plan | Yes, logo on schedule and dashboard |
| Email from your own address | Yes, custom SMTP server | Yes, every plan | Yes, custom "from" address |
| SMS under your brand | Reminders are a Cal.com feature; sending from your own number isn't documented on the pages reviewed | Business plan only, with WhatsApp | Email and text reminders included |
| Footer or "powered by" line | Removed with branding removal (Teams) | None | Redirect URL configurable |

The domain row is the one to nail down before paying. Cal.com's own blog, published in July 2026, lists custom domains and complete branding removal as core features. A competitor comparison page published in November 2026 states that Cal.com booking links stay on cal.com. Both can be true if a custom domain sits on a higher plan than branding removal does, but the public plan table doesn't resolve it. Ask support which plan maps your own domain to the booking page, and get the answer for the specific plan you're buying.

The rest of the Cal.com feature list is solid and matters if you're embedding rather than just branding: API-first architecture, React Atoms for native scheduling components, two-way sync with Google Calendar, Outlook and Apple Calendar, two-way Salesforce and HubSpot sync, Stripe payments inside the booking flow, round-robin groups and routing forms. 👉 [Check what the Teams plan includes](https://refer.cal.com/frvps-hb3z)

## Which setup fits which reader

**Solo operator or single-location service business.** You need a branded page, payments and reminders, and nothing else. Cal.com Free handles one person at $0. If the Cal.com logo on the page is unacceptable, compare the cost of removing it: Cal.com Teams runs $144 a year for one seat, while Sprintful Basic runs $90 a year and includes your own domain on the entry plan. That's the whole decision at this size.

**Agency or web studio reselling booking to clients.** SuperSaaS is built for this: resellers get 20% off paid plans, set their own fees to end clients, and can log into a client account as admin to troubleshoot later. Sprintful Enterprise covers up to 50 users for $3,000 a year with SSO and an audit log. If you'd rather build the booking layer once and resell it as software, you're in the next category.

**SaaS product team embedding scheduling.** OnSched sells a white-label scheduling API with HIPAA and SOC 2 compliance, a sandbox at signup, and a stated path from proof of concept in under a day to full integration in 30 days or less. Cal.com is the other credible route, with API v2 and the on-prem option for teams that need it inside their own infrastructure. Both are API products first. Neither is a booking page with an API bolted on.

**Multi-location brand or franchise.** Periodic was designed around locations from the start: each location gets its own branded booking site, all locations sit in one dashboard, and HQ can lock configuration that individual sites can't override. It handles rooms and equipment as bookable resources alongside staff, claims GDPR and PCI compliance, and integrates Stripe so deposits land in your own account. Its setup guidance says two to four hours for a small business and first locations live within days of HQ configuration, though that page dates from mid-2024, so treat the timeline as indicative. Cal.com Organizations covers the same ground differently, with unlimited sub-teams and role-based permissions at $28 per user per month.

**Healthcare, finance or anything regulated.** OnSched states HIPAA and SOC 2 compliance and has been used for high-volume public health scheduling in Canada. Periodic states GDPR and PCI. SuperSaaS states EU GDPR compliance. Cal.com Organizations lists SOC 2 and ISO 27001; HIPAA appears in some third-party plan breakdowns but not consistently, so if you handle patient data, get that in writing rather than inferring it from the compliance line.

## How long until it's live

Cal.com Free is usable the day you sign up, and Teams and Organizations both start with a 14-day trial, so a small team can be running inside an afternoon. Enterprise and on-prem go through a sales conversation and an onboarding process, which is where the timeline stretches.

OnSched publishes the tightest schedule of the API vendors: sandbox immediately, proof of concept in under a day, most full integrations live within 30 days with a technical account manager. Periodic's small-business configuration is a single two-to-four-hour session, with multi-location networks live on their first cohort of sites within days. SuperSaaS offers an unlimited free trial with no time limit but a cap of 10 upcoming appointments, enough to configure the full booking flow and hand it to a client before any money changes hands.

## Before you pay

For most teams the answer is Cal.com Teams on yearly billing, because $12 per user per month buys branding removal, round-robin and routing without an Enterprise conversation. Stay on Free if there's one of you. Go to Organizations only when SSO, sub-teams or a compliance document is on someone's checklist. Look at OnSched or Periodic instead if the product you're building is scheduling itself, or if you're running many locations with shared resources.

Two things to confirm in writing first. Ask which plan puts the booking page on your own domain, since branding removal and custom domains are not the same line item on any of these vendors. Then ask how a user stops counting as active, because per-user billing on a team with contractors and seasonal staff depends entirely on that definition. 👉 [Start with the Cal.com plan comparison](https://refer.cal.com/frvps-hb3z)
