# Med spa AI appointment booking: can it write back to your calendar, is it HIPAA-covered, and what will you actually pay? (CloseBot plans compared)

Three things decide whether an AI booking tool earns its keep at a med spa. It has to book against live availability and write the change back into the calendar your team already uses. The compliance claim has to come with a signed BAA. Setup should take days, not a quarter. CloseBot sits in the conversation-AI camp: it handles inbound conversations, books appointments, and charges by message volume rather than by seat. There is a free tier with 100 message responses a month, a business tier that starts at 500, an agency tier built for resellers, and a custom Growth plan, which is the only tier where HIPAA compliance is documented.

Base subscription prices for the paid tiers are not published anywhere on CloseBot's site. That single fact shapes the buying advice below more than any feature list, because your bill will be driven by message volume and by whether your booking system can be connected at all.

> **Quick pick:** start on the free plan or the 7-day paid trial and measure your real message volume before you commit to a ceiling. If you handle PHI at volume, or you run several locations, the Growth (Enterprise) plan is the documented HIPAA route.
> 👉 [Start on CloseBot's free plan and see the current tier limits](https://app.closebot.com/a?fpr=li87)

## CloseBot plans at a glance

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| **Free** | 100 message responses a month included; $0.08 per message beyond that; knowledge library storage billed on text size; no commitment | $0 base + usage | Monthly, pay as you go | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | 500 messages a month included on any paid business plan; you can raise the ceiling monthly and get bulk pricing at higher tiers; overage billed at a 2x rate from your wallet | Base price not published, messages included up to your ceiling | Monthly | [See business tier](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Per-message rate you re-bill to clients at your own markup; sub-account wallets paid through your Stripe account; white-label and re-billing views; 7-day agency trial | $0.012 per message on the plans page (a separate help article lists $0.006) | Monthly, wallet top-ups | [Check agency terms](https://app.closebot.com/a?fpr=li87) |
| **Growth (Enterprise)** | SLAs, compliance including HIPAA, quarterly audits, high volume, a dedicated Enterprise builder who maintains your agents | Custom quote | Custom | [Ask about Growth](https://app.closebot.com/a?fpr=li87) |

Three details in that table matter more than the numbers.

**Message counting is not one-to-one with conversations.** CloseBot bills one message as one segment, unless you use the Agent Node with expanded tools and instruction size, in which case you are billed token costs and a single message can consume several segments. A chatty qualification flow costs more than a short one.

**There are no refunds.** CloseBot's own plans page says so directly, and points you to the free plan and the 7-day trial of any paid plan instead. Budget for testing before you are billed, not after.

**The API key question is worth asking in writing.** CloseBot's plans page states that it does not allow bring-your-own-key because of the security risk. An April 2026 help article still describes V2 as requiring your own OpenAI or Anthropic key. The plans page is the newer document, and it also states that HIPAA accounts are routed to Anthropic for all message and agent processing. Get the current answer from support before you build a cost model around either version.

## What AI appointment booking has to do before it pays for itself

The average med spa sees 245 patient visits a month, and every one of them starts with a booking request that somebody has to answer. AmSpa's 2024 industry data, cited across vendor documentation, also puts repeat patients at 73% of the med spa base. Miss the rebooking and the revenue leaves quietly. Responding to a new lead within 5 minutes rather than 30 measurably improves the odds of qualifying it, per the Lead Response Management work MIT Sloan and InsideSales published.

Those three numbers point at four jobs an AI booking tool should own:

1. **Book, reschedule, and cancel against live availability, then write the change back.** If the agent cannot see the real schedule and push the change into the system your front desk reads, you get double bookings and re-keying. An agent that only answers the phone and takes a message solves the smallest part of the problem.
2. **Backfill cancellations from a waitlist.** A cancellation at 9am for a 2pm laser slot is recoverable revenue if the message goes out immediately and the first reply takes it.
3. **Recall on the treatment interval, not on a generic drip.** Botox, filler maintenance, and laser series all have different return windows, and the recall should fire on yours.
4. **Work unused memberships and package balances before they lapse.** Prepaid sessions that expire unused are a refund request waiting to happen.

CloseBot's fit against those four jobs depends entirely on which booking system you run. Its native integrations are HubSpot and HighLevel. For med spa scheduling systems, a published October 2026 case study describes CloseBot's Enterprise team building a Zenoti booking flow through the Zenoti API: add service to cart, get a booking ID, check availability, book, check for a consultation fee. The same case study lists Boulevard, Vagaro, Mangomint, and Aesthetic Record as still to come. That is honest and useful: if your calendar is Zenoti and you are on an Enterprise arrangement, write-back is a solved problem. If it is Boulevard, ask what exists today rather than what is planned.

The case study itself is worth reading as a scale reference. MedSpa Media Group runs 43 med spas, fields 800 to 900 new inbound leads a week, sent 9,200 AI replies in a month, and reports roughly 251 team hours saved per month with zero downtime since joining in April 2026.

## HIPAA-aware, HIPAA-grade, and BAA included are three different promises

Vendors in this category use compliance language that sounds interchangeable and is not.

**"HIPAA-aware"** is the loosest. One med spa platform describes encrypted data in transit (TLS 1.3) and at rest (AES-256), role-based access, and a full audit trail, then calls its workflows "HIPAA-aware" without claiming a BAA. Encryption and audit logs are necessary; they are not the same as a business associate agreement.

**"HIPAA-grade"** is a marketing phrase rather than a legal category. One AI receptionist vendor uses it while stating separately that it signs a BAA before any protected health information flows, which is the sentence that actually matters.

**"BAA on every paid plan," backed by SOC 2 Type II**, is the clearest position in this group. A HIPAA automation platform states it explicitly, alongside an audit log on every agent action. SOC 2 Type II means an independent auditor examined the controls over a period, not that the vendor filled in a questionnaire.

CloseBot's documented position sits closer to the second model. Its help documentation states it is HIPAA compliant with Anthropic and routes all HIPAA accounts to that provider, and the MedSpa Media Group case study names the Growth Plan (Enterprise) as the tier that includes HIPAA compliance. A publicly posted BAA policy is not something I could confirm. If you are a covered entity, ask for the BAA before you sign, and ask which plan it attaches to.

One rule gets skipped constantly: **cash-pay is still PHI.** Treatment records, before-and-after photos, and health histories are protected health information even when no insurance claim is ever filed. A med spa that takes cards and no insurance is still a covered entity in the ordinary case. Any tool that touches those records needs the same agreement as a billing system would.

## Where the AI has to stop

Intake and triage are safe to automate. Clinical clearance is not.

The workable split, as one HIPAA platform describes it: agents collect intake, surface a missing consent or an expired good faith exam to staff before the appointment, and route anything clinical to a human. They do not recommend treatments, do not clear a client for a procedure, and do not mix promotions into clinical communication. Whether a consent or GFE is current stays the medical director's call under your state's rules.

The flags themselves are rule-based and easy to audit. Real examples from med spa intake configuration:

- **Accutane within the last 6 months** → defer treatment until 6 months after discontinuation.
- **Pregnancy or breastfeeding** → treatment contraindicated.
- **On blood thinners** → higher bruising risk, informed consent required before treatment.

An agent that catches those three and routes them to a person is doing real clinical risk reduction. An agent that answers "you're fine to come in" is creating liability. When you evaluate any vendor, ask to see the flag logic and who can edit it.

## Who should wait before buying

If your front desk already answers most calls live, or you take fewer than a handful of consult requests a day, the waitlist and reminder features inside your existing booking software will recover most of the lost revenue at no added cost. Adding an AI layer on top of a scheduling system it cannot write back to creates work rather than removing it.

If what you actually need is charting, inventory, POS, and memberships in one login, a conversation platform is the wrong purchase. Some med spa suites bundle booking, charting, inventory, follow-ups, CRM, and membership billing with no per-staff fees, a 24-hour setup, and a 30-day free trial without a credit card. That is a different product category, and comparing the two on price alone will mislead you.

Multi-location groups and MSOs have a separate requirement: one approved inquiry-to-consult process across locations, routing by location, and a single audit trail a compliance reviewer can pull. Ask specifically how per-location routing is configured before you pilot.

## How the main options compare

None of these vendors publishes a subscription price list, so treat any figure you see quoted in a review with suspicion.

| Tool | What it is | Published pricing | Notable verified details |
| --- | --- | --- | --- |
| **CloseBot** | Conversation AI with booking, built for businesses and agencies | Free tier, $0.08/message overage, agency rate $0.012/message, Growth custom | Native HubSpot and HighLevel; Zenoti booking via API built by Enterprise team; HIPAA on Growth |
| **Ideally** | AI agents for US med spas | Not published; month-to-month, no contracts, cancel anytime | Voice, text, web chat and DM; missed-call text-back; screening questions; human handoff |
| **Lippy AI** | AI receptionist for aesthetic clinics | Not published | Claims 100% of calls answered; books against live provider availability and writes changes back; browser live demo (recorded) |
| **Booking Pro AI** | Med spa suite with AI receptionist | Not published; 30-day free trial, no credit card | Booking, charting, inventory, CRM, memberships; no per-staff fees; live in 24 hours; phone, WhatsApp, SMS, web chat |
| **AgilityOS** | AI appointment scheduler | Not published; early access | Phone agent books, confirms, reschedules across phone, chat and email |
| **Keragon** | HIPAA automation platform, not an EHR | Not published; BAA on every paid plan | 400+ healthcare integrations; SOC 2 Type II; audit log per agent action; per-location routing for MSOs |

Two lines in that table deserve emphasis. Keragon explicitly does not replace your EHR, which makes it a glue layer rather than a front desk. AgilityOS is still in early access, so you would be joining a rollout rather than buying a finished product.

## The decision rule

If you run one location, take a moderate volume of DMs and after-hours calls, and your booking system is HubSpot, HighLevel, or Zenoti with an Enterprise arrangement, CloseBot is a reasonable place to start: the free tier costs nothing to test, the 7-day trial covers a paid plan, and the per-message model means a quiet month is a cheap month. Budget for the message ceiling rather than the base price, and confirm the API key and BAA answers in writing first.

If you need charting and payments in the same login, buy a suite. If you run multiple locations and the compliance story has to survive an audit, pay for the tier that includes per-location routing and a reviewable audit trail, whoever you choose.

Two questions to settle before you enter a card number, with any vendor:

1. **Will you sign a BAA, and on which plan?** Get the answer in an email, not from a marketing page.
2. **Can you show a live reschedule writing back into my calendar?** Ask them to move an existing appointment in front of you, then check your own schedule for the change.

👉 [Compare CloseBot's plans and start on the free tier](https://app.closebot.com/a?fpr=li87)
