# Customer Routing Agent

> A single Claude Opus agent with 4 tools, deployed in Make.com, routing
> inbound customer requests with audit-grade logging in Google Sheets.

**Stack:** Make.com · Google Forms · Google Sheets · Claude Opus 4.7 (Anthropic SDK, BYO)

---

## What it does

A small support team receives unstructured customer requests through a
form. The agent classifies each request, routes it to the right employee
by priority criteria, drafts a language-aware reply grounded in the
company KB, and pushes to CRM — end-to-end in one Make scenario.

Done manually: 5–10 minutes per ticket, error-prone, no audit grade.
Done with rule-based automation: rigid, brittle to new categories.

## Inputs

| Source                        | What it provides                                                                                  |
|-------------------------------|---------------------------------------------------------------------------------------------------|
| **Google Form**               | Customer payload: name, email, description, category, urgency, language hint                      |
| **Employees Sheet**           | Roster with `name`, `email`, `unit` (Support / Finance / Product), `seniority`, `assigned_requests` counter |
| **KB tab** (in Sheets)        | Q&A pairs, version-controlled — grounds the agent's reply                                         |
| **Requests Sheet** (read-back)| Audit history of prior tickets for downstream review                                              |

## Outputs

| Sink                              | What gets written                                                                                       |
|-----------------------------------|---------------------------------------------------------------------------------------------------------|
| **Requests Sheet** — new row      | `timestamp`, customer, category, urgency value, assigned employee, **logged request + logged AI reply** |
| **Employees Sheet** — counter row | Chosen employee's `assigned_requests` → `n + 1` (load-balanced routing)                                 |
| **CRM Webhook**                   | HTTP GET with `{Name, Email, Description, Assigned}` JSON payload                                       |
| **Customer reply** (in log)       | Formal draft in customer's detected language, KB-grounded, locale-correct salutation + sign-off         |

**Routing priority criteria** (how the agent picks the assignee):

1. Map `Category` → `Unit` (Billing → Finance, Technical Support → Support, Product Feedback / Sales → Product, Other / blank → Support fallback)
2. If `Urgency = High` → filter to `Seniority = Senior` within that Unit
3. Sort remaining candidates by `assigned_requests` **ASC** → pick first row (lowest current load)
4. Increment that employee's counter by `1` so the next ticket lands fairly

## Architecture: 1 Agent + 4 Tools

```
                Make Scenario  ---  Run-an-Agent
            +-----------------------------------------------+
            |                                               |
            |   +------------------+   calls                |
 Customer   |   | Claude Opus 4.7  +---> search_employee    ---> Employees Sheet
    |       |   | Agent            +---> increment_counter  ---> Employees Sheet (+1)
    v       |   | (Prompt + KB)    +---> append_request     ---> Requests Sheet
 Google Form+-->+------------------+---> notify_crm         ---> CRM Webhook
  (webhook) |                                               |
            +-----------------------------------------------+
```

## Agent System Prompt (sanitized example)

The whole agentic workflow — routing rules, reply format, tool calls,
stop condition — lives in a single prompt. Prompt edit replaces scenario
rebuild.

```text
You are a customer-request routing agent for {COMPANY}.

YOUR JOB, PER CASE
1. Classify the request by category and detect the language.
2. Pick an employee using the tools provided — never invent assignments.
3. Append the request and your drafted reply to the audit log.
4. Notify the CRM with the assignment payload.

ROUTING RULES
- Map Category → Unit:
    Billing             → Finance
    Technical Support   → Support
    Product Feedback    → Product
    Sales Inquiry       → Product
    Other / blank       → Support (fallback)
- If Urgency = High → filter candidates to Seniority = "Senior" within
  that Unit.
- Sort remaining candidates by `assigned_requests` ASC, pick the first.
- Call `increment_counter(employee_id)` so the next request is balanced.

REPLY RULES
- Detect language from description; reply in THAT language. Do not
  translate.
- Salutation: formal register only (Sie / vous / usted). Use
  locale-correct greeting: "Dear {full name}," (EN), "Sehr geehrte/r
  {full name}," (DE), "Cher/Chère {full name}," (FR).
- Sign-off: "Your {COMPANY} Support Team" or locale equivalent.
- Answer ONLY using the KB Q&As in your context. If the request falls
  outside the KB, write a short formal acknowledgement that a human
  will review.
- Style: short, direct, action-oriented. No filler.

TOOLS (one call per turn)
- search_employee(unit, senior_only) → candidate rows
- append_request(case_id, category, urgency, assigned, language, reply)
    → row in the audit log
- increment_counter(employee_id) → +1 to assigned_requests
- notify_crm(name, email, description, assigned) → HTTP GET to webhook

STOP after notify_crm succeeds.
```

KB Q&As are appended to the prompt at deploy time (version-controlled in
the Make export). Make handles form trigger, run logs, and connections.
Sheets is the single source of truth — KB, Employees, Requests, Errors
live as separate tabs.

## Key Decisions

| Decision                                | Why                                                            | Trade-off                                  |
|-----------------------------------------|----------------------------------------------------------------|--------------------------------------------|
| **1 agent + 4 tools** (not module flow) | Prompt edit replaces scenario rebuild                          | Latency 15–40s · debugging in LLM trace    |
| **BYO Claude API**                      | Per-run cost visible · model-swap = config, not rebuild        | Customer owns API quota + billing          |
| **`search_employee` returns all rows**  | New employee = new sheet row · routing matrix human-readable   | Scale ceiling ~200 employees               |
| **Timestamp = `{{now}}` from Make**     | Deterministic · no date hallucination · zero token cost        | —                                          |
| **KB inline in system prompt**          | Version-controlled · prompt-cache savings at scale             | Edit KB = edit agent · caps at ~100 Q&As   |

## Lessons

1. **Cut before you build.** I scoped a wider module flow from the
   requirements, then trimmed: one Search step did natively what I'd
   planned as three. Every module needs a one-sentence "why" — or it
   shouldn't exist.

2. **Filter, not router.** Senior-only review on High urgency is a binary
   fork. A filter on the existing path is lighter than a parallel router
   branch — same logic, less surface area to read.

3. **Verify in three places.** Every test checks (a) new log row, (b)
   employee counter increment, (c) webhook OK. Single-place verification
   ("the row appeared") hides half the bugs.

## What this is NOT

- Not a product. It's a pattern — same shape ships in pure Google
  Workspace (Forms + Sheets + Apps Script + Gemini) or n8n with zero
  structural change.
- Not the final architecture for production. A real support team would
  push KB to a versioned doc, add a human-in-loop on low-confidence
  decisions, and instrument latency/cost dashboards.
- Not replacing humans. It auto-resolves the routine, escalates the
  unclear.

## Bridge to other domains

Structurally identical to inbound deal-flow triage in venture capital:
unstructured inbound (founder DM, cold deck, partner referral) → typed
classifier (sector / stage / geo) → routing with partner-level guardrail
on hot deals → KB-grounded first-touch reply → push to Affinity/Attio.

Same agent + tools pattern applies to lead routing, ticket assignment,
expense classification, contract intake — anywhere unstructured input
meets a typed taxonomy + a small set of side-effects.

---

Live demo on request — amina.ouazzae@gmail.com · [aminaouazzae.com](https://aminaouazzae.com)
