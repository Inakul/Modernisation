# Discovery Workshop Framework
## Reusable Template for All IBM i Client Engagements

*This framework can be adapted for any A1 IBM i client. Customise the client-specific sections while keeping the methodology consistent.*

---

## Pre-Engagement Checklist

- [ ] Client agreement signed and payment received (50% upfront)
- [ ] Key stakeholders identified and interview slots booked
- [ ] A1 infrastructure team briefed on the engagement
- [ ] AI tool access set up (Claude Code and/or IBM Project Bob)
- [ ] Client NDA in place (if not already covered by existing MSA)
- [ ] Project plan and timeline shared with client
- [ ] Shared workspace/folder set up for deliverables

---

## Week 1: Current State Assessment

### Day 1-2: Kickoff and Orientation
- **Kickoff meeting** with project sponsor and key stakeholders (1 hour)
- Confirm scope, timeline, and success criteria
- Identify all systems in scope (primary AS400 applications + integrations)
- Request access to documentation, code repositories, and system specifications
- Schedule stakeholder interviews

### Day 3-5: Stakeholder Interviews
Conduct 30-60 minute interviews with the following roles:

| Role | Focus Areas |
|------|------------|
| IT Manager / CTO | Strategic priorities, pain points, budget constraints |
| AS400 Operations | System architecture, daily operations, known issues |
| Business Users (2-3) | How they use the system, what frustrates them, what they wish it could do |
| Integration Team | How AS400 connects to other systems (SAP, Azure, web, etc.) |
| Finance/CFO (optional) | Cost of current maintenance, appetite for investment |

### Day 3-5 (parallel): AI-Assisted Codebase Analysis
- Run Claude Code analysis on the codebase to:
  - Map all program entry points
  - Trace execution paths and dependencies
  - Identify dead code and unused modules
  - Surface implicit couplings between components
  - Generate initial documentation of business logic
- Document findings in the Application Inventory

---

## Week 2: Deep Dive and Integration Mapping

### Day 6-8: Infrastructure and Integration Audit
- Map the AS400 LPAR configuration on A1 Power10
- Document all integration touchpoints:
  - APIs and web services
  - Batch file transfers
  - Database connections
  - Third-party system integrations (SAP, Azure, ServiceNow, etc.)
- Assess data flows and data quality

### Day 8-10: Gap Analysis
- Compare current capabilities with modern alternatives
- Identify components that are candidates for:
  - **Keep as-is** (working well, low risk)
  - **API wrapping** (expose to modern systems without rewriting)
  - **Refactoring** (modernise code but keep on IBM i)
  - **Replatforming** (move to cloud/modern stack)
  - **Replacement** (retire and replace with SaaS/COTS)

---

## Week 3: Options Analysis and Risk Assessment

### Day 11-13: Modernisation Options Evaluation
For each candidate component, evaluate:

| Criteria | API Wrap | Refactor | Replatform | Replace |
|----------|----------|----------|------------|---------|
| Cost estimate | | | | |
| Timeline | | | | |
| Risk level | | | | |
| Business disruption | | | | |
| Skills required | | | | |
| Dependencies | | | | |

### Day 13-15: Risk Register
Build a risk register covering:
- Technical risks (data migration, integration breakage, performance)
- Operational risks (business continuity, training, change management)
- Financial risks (cost overruns, ROI uncertainty)
- Workforce risks (skills gaps, knowledge transfer)
- Vendor/partner risks (partner capability, tool maturity)

---

## Week 4: Roadmap and Recommendations

### Day 16-18: Build the Roadmap
- Define phases with clear milestones and decision gates
- Sequence components by risk and value (quick wins first)
- Build budget estimates by phase
- Identify partner requirements for each phase
- Define success metrics for the modernisation program

### Day 19: Internal Review
- A1 team reviews all deliverables for quality and consistency
- Prepare executive presentation

### Day 20: Executive Presentation
- 2-hour workshop with client leadership team
- Present findings, options, and recommendations
- Facilitated discussion on preferred approach
- Agree next steps and timeline for decision

---

## Deliverables Checklist

| # | Deliverable | Format | Owner |
|---|------------|--------|-------|
| 1 | Application Inventory & Dependency Map | Diagram + .docx | A1 |
| 2 | AI-Generated Codebase Analysis Report | .docx | A1 |
| 3 | Stakeholder Interview Summary | .docx | A1 |
| 4 | Integration Audit Report | .docx | A1 |
| 5 | Modernisation Options Matrix | .xlsx | A1 |
| 6 | Risk Register | .xlsx | A1 |
| 7 | Phased Modernisation Roadmap | .pptx | A1 |
| 8 | Budget Estimate (by phase) | .xlsx | A1 |
| 9 | Executive Summary Presentation | .pptx | A1 |

---

## Post-Engagement

- Send all deliverables within 2 business days of final presentation
- Schedule 30-minute follow-up call for 2 weeks after delivery
- Propose advisory retainer if client proceeds with modernisation
- Capture lessons learned for future engagements
- Begin building case study (with client permission)

---

## Customisation Notes

When adapting this framework for a new client, update:
1. The stakeholder interview list (roles vary by organisation)
2. The integration touchpoints (depends on their tech stack)
3. The modernisation options (some clients may have constraints)
4. The budget range (depends on system complexity)
5. The timeline (4 weeks is standard, but can be compressed to 3 or extended to 6)
