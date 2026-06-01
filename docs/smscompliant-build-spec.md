# SMScompliant — Build Spec & Customer Validation Plan

> The winning opportunity from the venture-studio analysis: a lightweight Part 135 SMS
> ("Safety Management System") compliance platform for small operators facing the FAA
> SMS mandate. This doc is the one-page build spec plus the validation script to run
> **before** writing production code.
>
> ⚠️ Verify all regulatory dates/requirements (SMS rule, compliance deadline, FAA
> "acceptance" expectations) against current FAA guidance before quoting them to a
> customer. Treat the dates below as placeholders to confirm.

---

## 1. One-line pitch

"Get your Part 135 operation SMS-compliant before the FAA deadline — without hiring a
safety department — and stay compliant with reporting, risk assessments, and an
inspector-ready manual that updates itself."

## 2. Who it's for

- **Primary:** Small Part 135 charter operators (1–20 aircraft), air-tour (91.147),
  and similarly-sized ops newly pulled into the SMS mandate.
- **Economic buyer:** Owner / Director of Operations / Chief Pilot (often the same
  person at this size).
- **Why now:** The mandate converts a "nice to have" into a "your certificate depends
  on it" purchase with a hard deadline.

## 3. The job to be done

1. Stand up an FAA-acceptable SMS (the four pillars: Safety Policy, Safety Risk
   Management, Safety Assurance, Safety Promotion).
2. Produce an inspector-ready SMS manual + records.
3. Keep it alive: collect hazard reports, run risk assessments, track corrective
   actions, document safety meetings — with an audit trail.

---

## 4. MVP scope (build in 8–12 weeks)

**In scope (v1):**

| Module | What it does | Why it matters |
|---|---|---|
| Org & roster | Operator profile, accountable executive, safety manager, crew list | Required SMS roles; seeds everything else |
| Hazard reporting | Web form + unique QR/link for crews to file reports (anonymous option) | The heartbeat of an SMS; proves "Safety Assurance" |
| Risk assessment | Severity × likelihood matrix, risk scoring, mitigation notes | Core "Safety Risk Management" pillar |
| Corrective actions | Track issue → owner → due date → closure, with status | What inspectors actually audit |
| Safety meetings | Log agendas/minutes/attendance | "Safety Promotion" evidence |
| Manual generator | Templated SMS manual; AI-assisted hazard/risk drafting; merges org data | The deliverable that makes them compliant fast |
| Audit export | One-click PDF/zip of manual + records + activity log | The "show the inspector" moment |

**Explicitly OUT of v1** (resist scope creep):

- Native mobile app (mobile-responsive web only)
- Training/qualification records (that's product #2 — bundle later)
- Duty/rest & fatigue (product #3)
- SSO, multi-operator/holding-company hierarchies
- Integrations (scheduling/maintenance systems)

## 5. Technical approach (solo + AI-agent buildable)

- **Stack:** Next.js (app + API routes) on Vercel; Postgres + Auth via Supabase;
  file/PDF export server-side. All available in this environment's MCP toolset.
- **AI usage (Claude API):** (a) draft hazard descriptions/risk narratives from short
  inputs; (b) generate manual sections from templates + operator data; (c) summarize
  open corrective actions for the safety meeting. Keep AI as *assistive drafting a
  human approves* — never an unreviewed compliance assertion (liability).
- **Data model (core tables):** `operators`, `users`, `hazard_reports`,
  `risk_assessments`, `corrective_actions`, `safety_meetings`, `manual_sections`,
  `audit_events`. Every mutation writes to `audit_events` (immutable trail).
- **Security posture:** row-level security per operator; per-operator data isolation;
  encrypted at rest; export is operator-scoped. Compliance buyers care about this.

## 6. Pricing

- **Deadline package (cash now):** $1,500–$3,000 one-time — manual build + setup +
  onboarding call. Funds the business before MRR ramps.
- **Subscription:** $99 / $199 / $399 per month by fleet size, billed annually
  preferred (improves cash + reduces churn).
- **Anchor:** position vs. the cost of a part-time safety consultant ($X,000/mo) or a
  finding on your next FAA audit.

## 7. Go-to-market (first 90 days)

1. **Your network first.** Check-airman + 25-yr UPS credibility is the unfair
   advantage. Warm intros to chief pilots / DOs at small 135s.
2. **Authority content:** a "Part 135 SMS deadline" explainer + checklist; one webinar.
   Capture emails.
3. **Associations/channels:** NATA, regional 135 operator groups, air-tour groups,
   HAI/VAI for rotor. Offer the webinar to their members.
4. **SEO/long-tail:** "Part 135 SMS deadline", "SMS manual template 135", "how to pass
   SMS audit". Buyers are searching this now.
5. **Consultant partnerships:** aviation safety consultants who'd rather resell
   software than build it; revenue-share.

## 8. Success metrics

- **Validation gate (pre-build):** ≥ 10 qualified interviews, ≥ 5 "I'd pay for this,"
  ≥ 3 verbal LOIs / pre-orders for the deadline package.
- **MVP gate:** 10 paying operators within 90 days of launch.
- **Traction target:** ~150 accounts × ~$200/mo ≈ $30k MRR; setup fees layer on top.

## 9. Top risks & mitigations

| Risk | Mitigation |
|---|---|
| Incumbents price down into the long tail | Win on simplicity + price + your name; move fast before they care |
| Deadline slips → urgency drops | Need persists; lead with risk/audit pain, not just the date |
| FAA "acceptance" criteria shift | Stay close to FAA guidance; templates updatable centrally |
| Liability if AI output is wrong | Human-approval gate; disclaimers; you (an expert) review templates |
| Long compliance sales cycle | Deadline package creates urgency; annual billing |

---

## 10. Customer validation script (run 10 calls BEFORE building)

**Goal:** Falsify the idea cheaply. You are NOT selling — you're learning whether the
pain, urgency, and willingness-to-pay are real. Target: 10 small-135 / air-tour
DOs/chief pilots from your network. 20–25 min each.

### Recruiting message (text/DM/email)

> "Quick favor — I'm a UPS captain & check airman building a tool to help small 135
> operators get SMS-compliant before the FAA deadline without standing up a whole
> safety department. Not selling anything; I want 20 min to learn how you're handling
> it. Got a slot this week?"

### Call flow

**Warm-up (2 min)**
- Tell me about your operation — fleet size, type of flying, who wears the safety hat?

**Current state (5 min) — _listen, don't pitch_**
- Where are you today on SMS? (nothing / started / done)
- How are you tracking hazards/safety reports right now? (Walk me through the last one.)
- What tools do you use — spreadsheets, binders, a vendor?
- Who owns getting this done, and what's their deadline pressure?

**Pain & cost (5 min)**
- What's the hardest part — the manual, the ongoing reporting, the audit, the time?
- What happens if you're not compliant by the deadline? Has an inspector raised it?
- Have you priced consultants or software? What did you find / what did it cost?
- How many hours a month does safety paperwork eat today?

**Willingness to pay (5 min) — _ask, don't anchor first_**
- If a tool generated your SMS manual and kept your records inspector-ready, what would
  that be worth to you?
- _(After they answer)_ Would $199/mo + a one-time setup package feel high, low, or
  about right? Why?
- Would you rather pay monthly, or one-time to "just get compliant"?

**Commitment test (3 min) — _the real signal_**
- If I had this ready in ~60 days, would you want to be one of the first 10 operators
  on it? (Yes = real.)
- Would you put down a deposit / pre-order the deadline package at a founder price?
- Who else like you should I talk to? (referral = proof of network pull)

### Scorecard (fill out right after each call)

| Signal | Red | Yellow | Green |
|---|---|---|---|
| Has a real deadline/pressure | "someday" | "this year" | "I'm behind, need it now" |
| Current pain | shrugs | annoyed | actively spending time/money |
| WTP at ~$199/mo + setup | balks | "maybe" | "that's cheap vs. a consultant" |
| Commitment | polite no | "keep me posted" | deposit / "sign me up" |
| Referrals given | 0 | 1 | 2+ |

**Decision rule:**
- **≥ 5 greens on WTP _and_ ≥ 3 commitment-greens → build the MVP.**
- Mostly yellow → narrow the segment (e.g., air-tour only) and re-interview.
- Mostly red → kill it and move to survivor #2 (Training Records) or #3 (Drug & Alcohol).

---

## 11. First two weeks if validation passes

1. Lock the niche + pricing from interview data.
2. Scaffold Next.js + Supabase; ship the data model + auth + audit trail.
3. Build hazard reporting → risk matrix → corrective actions (the loop an inspector
   checks) first; manual generator second.
4. Onboard your 3 pre-order operators by hand; let their feedback write the roadmap.
5. Publish the "SMS deadline" explainer + open the webinar waitlist.
