# Is Cal.com worth it? What $0, $12 and $28 a seat actually buys, who should stay on free, and why the free self-hosting pitch no longer holds (full plan table)

Cal.com is worth paying for when more than one person shares the same inbound calendar. A solo user should stay on Free, which gives one person unlimited event types, unlimited calendar connections, Stripe and PayPal payments and two-way Salesforce/HubSpot sync for $0. Teams costs $12 per user per month on annual billing ($16 monthly) and adds round-robin distribution and routing forms. Organizations costs $28 ($37 monthly) and adds SSO, SCIM, a company subdomain and EU hosting.

One fact changes how you read every older review: Cal.com's commercial product stopped being open source on 15 April 2026. The public repository was renamed Cal.diy and relicensed under MIT, and it is not the same product.

Below are the four plans side by side, the real annual cost for a five-person team, the charges that sit outside the seat price, and the cases where a cheaper tool is the better call.

> One person booking clients: Free, $0, unlimited event types and calendars.
> A 5–20 person sales, support or recruiting team sharing inbound: Teams, $12 per seat per month billed yearly, after a 14-day trial.
> SSO, SCIM, a company subdomain, CRM-owner routing or EU data residency: Organizations, $28 per seat per month billed yearly.
> 👉 [Start on the free plan and upgrade only when a second host joins](https://refer.cal.com/frvps-hb3z)

## Cal.com plans and prices

| Plan | What it adds over the plan below | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | 1 user, unlimited event types and calendars, Stripe/PayPal payments, Calendly import, Salesforce and HubSpot two-way sync, Cal Video, 100+ integrations, email and SMS reminders | $0 | Free forever | [Open a free account](https://refer.cal.com/frvps-hb3z) |
| **Teams** | Shared availability, round-robin, collective and managed event types, recurring events, routing forms, booking analytics, workflows, custom notifications, Cal.com branding removed | $12/user/mo annual, about $16 monthly | Per seat, 14-day trial, annual saves about 25% | [Take Teams on annual billing](https://refer.cal.com/frvps-hb3z) |
| **Organizations** | Unlimited sub-teams, company subdomain, SAML SSO, SCIM, role-based permissions, attribute-based and CRM-owner routing | $28/user/mo annual, about $37 monthly | Per seat, 14-day trial | [Compare Organizations at $28 a seat](https://refer.cal.com/frvps-hb3z) |
| **Enterprise** | Dedicated onboarding, SLA and uptime guarantees, HRIS and directory integrations, priority support, dedicated database | Custom quote | Annual contract, quote only | [Ask for an Enterprise quote](https://refer.cal.com/frvps-hb3z) |

Two things about the plan ladder are easy to miss. Teams covers a single team. If sales, support and hiring each need their own admins and routing rules, that structure sits in Organizations. And the 25% annual discount is real money at team scale: $48 per user per year on Teams, $108 per user per year on Organizations.

## After April 2026, “free self-hosting” is no longer a reason to pick Cal.com

If a 2024 or 2025 review sold you on running Cal.com on your own server for nothing, that path has changed. On 15 April 2026 Cal.com moved its production codebase into a private repository. The public repo became Cal.diy, and the licence switched from AGPL to MIT.

Cal.diy is a community-maintained edition. Cal.com's own documentation recommends it for personal, non-production use and points commercial users to the hosted product or to an enterprise on-prem agreement. Third-party reviews of Cal.diy list what is missing: team scheduling, routing forms, workflows, SSO, Cal.ai and Insights. For a company, that set of gaps is most of what you would self-host for in the first place.

The community reaction was loud, particularly on Reddit, where users questioned the stated AI-security rationale and raised broader trust concerns. Whatever you make of the reasoning, the practical outcome is the same: a business that wants team features now pays for hosted Cal.com, negotiates an on-prem Enterprise deal, or picks a different vendor.

That matters for budgeting. “We'll just self-host it” used to be a legitimate way to avoid per-seat costs at 20+ people. It isn't anymore.

## What one person actually gets for $0

The free plan is the strongest argument Cal.com has. One user gets unlimited event types and unlimited calendar connections, email and SMS reminders, 100+ app integrations, Cal Video on every booking, Stripe and PayPal payments inside the booking flow, and two-way Salesforce and HubSpot sync. Developers get API v2 with more than 100 endpoints and no plan restrictions, so embedding scheduling in your own product does not require a paid seat.

Compare that with Calendly's free tier, which allows one event type and one connected calendar. If you are a freelancer, recruiter, coach or consultant who sends a link a few times a week, that difference alone decides the question. Cal.com Free is not a trial and does not expire.

The honest caveat: with one user, nothing on the paid tiers does anything for you. Round-robin, routing forms and shared availability all assume at least two hosts.

👉 [Create a free account with unlimited event types and calendars](https://refer.cal.com/frvps-hb3z)

## Where the bill goes past the seat price

The per-seat number is the easy part. These are the items that surprise people.

**SMS and AI credits.** Third-party sources report per-member monthly allowances of 0 on Free, 750 on Teams and 1,000 on Organizations, with credits resetting each billing cycle. Treat those figures as reported rather than official and confirm them on Cal.com before you build a reminder-heavy workflow on top of them. Messages sent outside the US and Canada reportedly bill at carrier cost plus a fee, so an international reminder campaign can cost more than the seats.

**Cal.ai.** Cal.ai is a phone agent that calls people to confirm or reschedule. Third-party reports put it around $0.29 per minute, and Cal.com's pricing page does not list a separate price for it. Budget it as a possible add-on and verify before you promise a client a per-minute number.

**HIPAA paperwork.** Organizations includes a signed Business Associate Agreement at no extra cost. Smaller teams that need a BAA on a lower tier can add one for a flat $300.

**EU hosting.** Cal.com announced on 30 July 2026 that Cal.eu would close on 1 November 2026. After that, EU-hosted scheduling is kept only for paid Organizations customers. Teams customers who were on Cal.eu were upgraded to Organizations free of charge and stay hosted in Europe; individual users were asked to migrate to Cal.com. Cal.com, Inc. is an active participant in the EU-U.S. Data Privacy Framework, which is the legal basis for transferring EU data to the US. If a contract requires EU residency, the answer is Organizations or another vendor.

👉 [See what Organizations includes at $28 a seat](https://refer.cal.com/frvps-hb3z)

## The arithmetic for a five-person team

| Plan, 5 seats | Annual billing | Monthly billing | Annual saving |
| --- | --- | --- | --- |
| Teams | $720/yr | $960/yr | $240 |
| Organizations | $1,680/yr | $2,220/yr | $540 |

Calendly Teams, for reference, is $16 per seat per month billed annually, which is $960 a year for the same five seats. Cal.com Teams undercuts that by $240 a year at identical headcount.

Whether the $720 earns its keep depends on what it replaces. If one person currently spends a few hours a week working out who takes which inbound call, spreading meetings across five calendars and chasing reminders, the seat price is smaller than the time. If the five of you each book your own meetings and never share a calendar, Teams is $720 for features nobody opens.

Run the same test on Organizations. The jump from $720 to $1,680 buys sub-teams, SSO, SCIM, a company subdomain and attribute-based routing. A five-person company that does not have an identity provider and does not route leads by CRM owner has no use for any of it.

## Who should not pay

Anyone who sends one or two booking links a month and wants a clean page with their availability on it. The free plan covers that permanently.

Teams is also a poor buy when nobody owns inbound. A scheduling link captures meetings someone already wants; it does not create them. Dropping a Cal.com link into the first cold email reads like a stranger making a demand, and the reply rate shows it. The link belongs after a prospect answers, not before.

If Cal.com's configuration depth is more than you need, three alternatives are worth pricing:

- **Calendly.** The invitee recognises the link, and the product is simpler to set up. Free is limited to one event type and one calendar; Standard is $10 per seat per month billed annually with unlimited event types and up to six connected calendars; Teams is $16 annual, $20 monthly; Enterprise is custom and reportedly starts around $15,000 a year.
- **Acuity Scheduling.** Built for service businesses selling appointments, packages and client forms. Starter is $16 per month billed annually ($20 monthly), Standard $34, Premium $69.
- **TidyCal.** A one-time-purchase option for solo operators who want to pay once. Its pricing has been reported inconsistently, so check the current figure before buying.

Chili Piper is the other name that comes up for enterprise inbound routing, at roughly $15,000 a year for bundled Routing and Scheduling tiers. That is a different budget bracket and a different buying process from a $12 seat.

## Setup time, ratings and what reviewers complain about

Basic booking takes minutes. The parts people pay for take longer. G2 shows 4.6 out of 5 from roughly 150 reviews, with ease of use and straightforward scheduling leading the praise and complex settings and a learning curve leading the complaints. Trustpilot sits around 4.7 from about 380 reviews as of September, and Cal.com runs a claimed profile there and replies to reviews. Product Hunt is around 4.8 from 84 reviews, with the critical ones focused on bugs and support.

The pattern across all three: a single booking page is easy, routing forms and multi-calendar logic are a configuration project. If you are buying Teams for routing, plan for someone to spend real time on it, and test the routing rules during the trial rather than after you have paid for a year.

👉 [Run the 14-day Teams trial before committing to annual billing](https://refer.cal.com/frvps-hb3z)

## FAQ

**Is Cal.com still open source?**
No. The commercial product has been closed source since 15 April 2026. Cal.diy is MIT-licensed, community maintained, and missing team scheduling, routing forms, workflows, SSO, Cal.ai and Insights.

**Is the free plan enough to run a business?**
For one person taking bookings, yes. It includes unlimited event types and calendars, payments through Stripe and PayPal, CRM sync and reminders. It stops being enough when a second host joins or you need round-robin or routing forms.

**Is Cal.com better than Calendly?**
Cal.com gives you more on the free plan and far more routing control. Calendly gives you a link invitees already recognise and a simpler setup. On team pricing, Cal.com Teams is $12 a seat against Calendly Teams at $16, both billed annually.

**What happens to Cal.eu users?**
Cal.eu closed on 1 November 2026. Teams customers there were upgraded to Organizations and stay hosted in Europe. Individual users were directed to Cal.com. At least one G2 reviewer reported being locked out of a Cal.eu account after a mobile app update in April 2026, so migrate rather than wait.

**Annual or monthly?**
Annual is about 25% cheaper: $48 per user per year on Teams and $108 on Organizations. Both paid plans include a 14-day trial, so test on the monthly equivalent first and switch once routing works.

## The decision rule

- One person, any number of event types, a link and a calendar: **Free**. Paying buys you nothing.
- Five to twenty people sharing inbound meetings, with someone spending hours a week on assignment: **Teams at $12**, after the trial.
- SSO, SCIM, a company subdomain, routing by CRM owner, or a contract that requires EU hosting: **Organizations at $28**.

Before you enter card details, confirm two things: what billing cycle starts when the 14-day trial ends, and whether your contracts actually require EU data residency, because that single requirement moves you from $12 to $28 a seat.

👉 [Pick your plan and start the trial](https://refer.cal.com/frvps-hb3z)
