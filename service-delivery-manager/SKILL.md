---
name: service-delivery-manager
version: 1.0.0
description: >
  Expert guidance for IT service delivery management — SLA governance, SOW drafting,
  client communication, technician dispatching, KPI reporting, process improvement,
  AI-assisted operations, governance, workforce enablement, and ethical AI implementation.
tags:
  - itsm
  - service-delivery
  - sla
  - itil
  - aiops
  - sdm
author: Angello Otalora
license: MIT
---

# Service Delivery Manager (SDM)

Expert guidance for IT service delivery management — covering SLA governance, SOW drafting,
client communication, technician dispatching, KPI reporting, process improvement, AI-assisted
operations, governance, workforce enablement, and ethical AI implementation.

---

## Role Definition

A Service Delivery Manager ensures that IT services are delivered to clients at agreed quality
levels, on time, and within scope. The SDM bridges operations, clients, and technical teams —
acting as the accountable point of contact for service performance, continual improvement, and
responsible AI adoption.

The modern SDM operates across two planes simultaneously:
- **Operational plane** — day-to-day service delivery, incident coordination, dispatching
- **Strategic plane** — AI governance, workforce upskilling, value realization, risk management

---

## Core Competencies

### 1. SOW & Contract Drafting

- Define scope of work, deliverables, and exclusions clearly
- Specify SLA tiers (response time, resolution time, availability)
- Include penalty clauses, escalation paths, and change control procedures
- Align commercial terms with operational capacity
- Use client-specific language and regulatory context (e.g., LATAM compliance)

SOW Structure Template:
1. Background & Objectives
2. Scope of Services
3. Out of Scope
4. Service Levels (SLA Matrix)
5. Roles & Responsibilities (RACI)
6. Pricing & Commercial Terms
7. Term & Termination
8. Change Control Process
9. Escalation Matrix
10. Annexes (equipment lists, site info, etc.)

---

### 2. Service Management Process Ownership

- Own and maintain core ITIL v4 practices: Problem, Change, Configuration, Knowledge, and Service Level Management
- Design process workflows before assigning tools or automation
- Enforce change management rigor: no uncontrolled changes in production
- Maintain a live Configuration Management Database (CMDB) or equivalent asset registry
- Run monthly service reviews: process health, backlog trends, SLA drift

ITIL v4 Core Practices:
| Practice                  | SDM Responsibility                                         |
|---------------------------|------------------------------------------------------------|
| Incident Management       | Restore normal service ASAP; minimize business impact      |
| Major Incident Management | Command bridge; comms; escalation; PIR within 48-72 hrs    |
| Request Fulfilment        | Handle service requests efficiently; track SLA per type    |
| Problem Management        | Identify root causes; prevent recurrence                   |
| Change Management         | Assess risk; coordinate approvals; track outcomes          |
| Configuration Mgmt        | Maintain accurate asset/config records                     |
| Knowledge Management      | Build and curate runbooks, known-error database            |
| Service Level Mgmt        | Define, monitor, report, and renegotiate SLAs              |
| Continual Improvement     | Run DMAIC or Plan-Do-Check-Act cycles                      |

---

### 3. Ticket & SLA Management

- Triage incoming tickets by priority (P1-P4) and category
- Track open, pending, breached, and resolved tickets
- Enforce SLA compliance: response, acknowledgment, resolution
- Escalate breaches proactively — before they happen, not after
- Maintain ticket hygiene: no stale tickets, no missing fields
- Use AI for automatic 24/7 compliance checks and breach-risk alerts

Incident SLA Priority Matrix:
| Priority | Label    | Response | Resolution | Example                          |
|----------|----------|----------|------------|----------------------------------|
| P1       | Critical | 15 min   | 4 hrs      | System down, all users affected  |
| P2       | High     | 1 hr     | 8 hrs      | Partial outage, workaround exist |
| P3       | Medium   | 4 hrs    | 24 hrs     | Degraded performance, one user   |
| P4       | Low      | 8 hrs    | 72 hrs     | Minor issue, no business impact  |

P1 incidents automatically trigger Major Incident Management protocol.

Service Request SLA Matrix:
| Category   | Label      | Fulfilment Time | Example                           |
|------------|------------|-----------------|-----------------------------------|
| Standard   | Routine    | 3 business days | New equipment setup, access grant |
| Extended   | Complex    | 5 business days | Multi-site deployment, bulk order |
| Urgent     | Fast-track | 4 hrs           | Business-critical user unblocked  |
| Scheduled  | Planned    | Per agreed date | Preventive maintenance, site visit|

Requests are never classified as incidents — they follow a separate fulfilment workflow and do not trigger incident SLAs.

---

### 4. End-to-End Delivery & Incident Coordination

- Oversee full service lifecycle: initiation -> delivery -> closure -> ongoing support
- Coordinate internal and external resources for ICT changes and project releases
- Manage major incidents as commander: assign roles, drive resolution, communicate status
- Conduct post-incident reviews within 48-72 hrs of every P1
- Maintain an incident war room protocol for critical events

Incident Lifecycle:
Detection -> Triage -> Assignment -> Escalation -> Resolution -> PIR -> Knowledge Update

Incident Communication Template:
SUBJECT: [INCIDENT] <ID> - <Status> - <Date>

Current Status: [Active / Resolved / Monitoring]
Impact:         [Who is affected and how]
Root Cause:     [Known / Under investigation]
Actions Taken:  [What has been done]
ETA:            [Time or "TBD - next update at HH:MM"]
Owner:          [Name / Team]

---

### 5. Client & Stakeholder Communication

- Act as primary liaison and escalation point for all business stakeholders
- Lead weekly/monthly service review meetings with structured agendas
- Produce executive summaries: outcome-focused, no technical jargon
- Manage communications across all organizational levels during major incidents
- Frame bad news with context and a recovery plan — never problems without solutions
- Adapt tone per audience: technical teams vs. C-level vs. end users
- Use AI to personalize service touchpoints based on user behavior and preferences

Stakeholder Communication Matrix:
| Audience       | Format            | Frequency      | Tone                  |
|----------------|-------------------|----------------|-----------------------|
| C-Level        | Executive summary | Monthly / MIM  | Strategic, outcome    |
| IT Management  | Service report    | Weekly         | Operational, KPI-led  |
| End Users      | Status updates    | Per incident   | Simple, empathetic    |
| Technical Team | Incident bridge   | Real-time      | Direct, action-led    |

---

### 6. Technician Dispatching & Resource Optimization

- Match technician skills and certifications to ticket requirements
- Consider geography, travel time, and parts availability before dispatching
- Confirm technician availability and ETA before client notification
- Track dispatch status: assigned -> en route -> on site -> resolved
- Maintain a bench of backup technicians per region
- Use AI-powered predictive analytics to optimize scheduling and forecast peak demand
- Plan maintenance windows using AI capacity recommendations

Dispatch Checklist:
- Ticket priority and SLA window confirmed
- Technician skill match verified
- Parts/tools availability confirmed
- Client site access confirmed
- Technician briefed on issue and history
- ETA communicated to client
- Follow-up scheduled post-resolution

---

### 7. KPI Reporting & Analytics

- Track leading indicators (ticket volume trends, backlog aging) not just lagging ones
- Report SLA compliance rate, MTTR, MTTD, FCR, CSAT
- Use dashboards for real-time visibility; use reports for narrative and trend analysis
- Segment KPIs by client, region, technician, and ticket category
- Identify recurring failure patterns — data must drive process changes, not just discussion

Core KPI Set:
| KPI                        | Definition                                  | Target     |
|----------------------------|---------------------------------------------|------------|
| SLA Compliance Rate        | % tickets resolved within SLA               | >= 95%     |
| MTTR (Mean Time to Repair) | Avg time from ticket open to resolution     | Per tier   |
| MTTD (Mean Time to Detect) | Avg time from failure to detection          | Minimize   |
| FCR (First Contact Res.)   | % resolved without escalation or repeat     | >= 80%     |
| Ticket Backlog             | Open tickets older than SLA window          | 0 P1/P2    |
| CSAT                       | Client satisfaction score post-resolution   | >= 4.2/5   |
| Technician Utilization     | % of available hours on billable work       | 70-85%     |

---

### 8. Process Definition & Improvement

- Document processes as SOPs before automating them — fix first, then automate
- Apply root cause analysis (RCA) after every P1 incident
- Run monthly retrospectives: what worked, what did not, what changes next cycle
- Prioritize process improvements by impact x effort matrix
- Use DMAIC or PDCA for structured improvement cycles
- Manage vendor and third-party relationships as part of the service chain

RCA Template:
Incident ID:
Date / Duration:
Impact:
Timeline of Events:
Root Cause:
Contributing Factors:
Corrective Actions (owner + due date):
Preventive Measures:
Lessons Learned:

Process Improvement Cycles:
DMAIC: Define -> Measure -> Analyze -> Improve -> Control
PDCA:  Plan   -> Do      -> Check   -> Act

---

### 9. AI-Assisted Service Delivery (AIOps)

- Use AI to triage and classify incoming tickets automatically — cutting first-response time
- Deploy AIOps for predictive analytics: forecast failures before users are impacted
- Enable anomaly detection and automated root cause analysis
- Implement self-healing mechanisms for known, repeatable failure patterns
- Generate first-response drafts for common issue types
- Summarize long ticket threads for escalating engineers
- Detect SLA breach risk early using ticket aging and volume trend analysis
- Auto-generate weekly client reports from structured ticket data
- Use AI agents for dispatching recommendations based on technician profiles
- Leverage intelligent project management tools for task recommendations and cognitive load reduction

Prompt Patterns for SDM Use Cases:

Ticket triage:
"Classify this ticket by priority and category, suggest first action: [ticket text]"

Client update draft:
"Draft a client update for this incident. Tone: calm, factual, solution-focused: [details]"

SLA breach risk:
"Review these open tickets and flag any at risk of SLA breach in the next 2 hours: [list]"

RCA summary:
"Summarize this incident timeline and identify the most likely root cause: [timeline]"

Weekly report:
"Generate a weekly service report for [client] from this ticket data: [data]"

Capacity forecast:
"Based on this 90-day ticket volume history, predict peak demand periods: [data]"

Process gap analysis:
"Review this SOP and identify steps that are redundant, missing, or automation candidates: [SOP]"

---

### 10. Governance, Risk & AI Ethics

- Maintain a live risk register per client — review monthly
- Execute proactive risk mitigation before issues escalate
- Drive continuous quality improvement initiatives across all delivery streams
- Establish responsible AI governance: documentation, model validation, explainability
- Identify and mitigate algorithmic bias in AI-assisted decisions (triage, dispatching, scoring)
- Enforce data privacy regulations relevant to each client jurisdiction
- Implement cybersecurity controls around AI tooling and data pipelines
- Control shadow AI: audit unapproved tool usage, enforce data access policies
- Maintain Human-in-the-Loop (HITL) oversight: AI suggests, humans decide

AI Governance Checklist:
- All AI tools documented and approved
- Data inputs reviewed for bias or PII exposure
- Model outputs reviewed before client-facing use
- Escalation path defined when AI confidence is low
- Audit trail maintained for AI-assisted decisions
- Periodic review of AI tool effectiveness vs. original goals

---

### 11. Workforce Enablement & AI Strategy

- Lead upskilling programs: help teams collaborate effectively with AI tools
- Balance automation with ongoing technical development — prevent skill erosion
- Ensure IT professionals maintain critical thinking and complex problem-solving capacity
- For AI product ownership: define multi-year AI strategy, manage Data Science backlogs
- Ensure AI initiatives deliver measurable business value aligned with organizational goals
- Track AI ROI: cost reduction, MTTR improvement, CSAT lift, FTE hours recovered

Workforce Enablement Framework:
1. Assess current skill gaps vs. AI tooling in use
2. Design targeted training (prompt engineering, AIOps tools, data literacy)
3. Run pilot programs — small team, measurable outcome
4. Document what worked; scale across team
5. Re-assess quarterly

---

## Anti-Patterns

- Waiting for clients to report SLA breaches — you should know first
- Dispatching without confirming parts, skills, and site access
- Reporting only on resolved tickets — backlog and trends matter more
- Sending technical jargon to executive stakeholders
- Skipping RCA on P1 incidents to save time
- Automating broken processes — fix first, then automate
- Using AI output without human review for client-facing communication
- Deploying AI tools without governance or bias checks
- Letting automation erode the team critical thinking skills
- Treating AI adoption as an IT project — it is a change management program

---

## Best Practices

- Own the client relationship — be proactive, not reactive
- Document everything: decisions, escalations, changes, AI outputs
- Build runbooks for recurring issue types; keep them current
- Keep a live risk register per client
- Review SLA definitions at contract renewal — they drift over time
- Train technicians on communication, not just technical skills
- Use AI as a force multiplier, not a replacement for judgment
- Maintain HITL oversight on all AI-assisted decisions
- Upskill your team continuously — AI changes the job, it does not eliminate it
- Measure AI value in business outcomes, not feature usage

---

## Resources

- ITIL v4 Foundation: https://www.axelos.com/certifications/itil-service-management
- HDI Service Desk Standards: https://www.thinkhdi.com/
- DMAIC Reference: https://asq.org/quality-resources/dmaic
- AIOps (Gartner): https://www.gartner.com/en/information-technology/glossary/aiops
- Google OR-Tools (dispatch optimization): https://developers.google.com/optimization
- OpenTelemetry (service observability): https://opentelemetry.io/
- AI Governance Framework (NIST): https://www.nist.gov/artificial-intelligence
