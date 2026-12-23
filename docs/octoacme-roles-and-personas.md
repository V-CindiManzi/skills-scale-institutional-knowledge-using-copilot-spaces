# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

These roles describe responsibilities to assign, not new staffing requirements. On smaller projects, one person may cover multiple roles. Record who owns each responsibility in the project one-pager.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA / Test Lead

### Role Summary
The QA / Test Lead owns the test approach and reports whether the release meets its acceptance criteria.

### Responsibilities
- Plan and coordinate acceptance testing with Developers, identify testability gaps, and triage defects
- Clarify ambiguous acceptance criteria with the Product Manager (PdM), who owns the criteria
- Report failed checks and unresolved quality risks to the Project Manager (PM) so they can assess the delivery impact

### Goals
- Catch regressions and missed acceptance criteria before release
- Make unresolved quality risks visible to the delivery team

### Typical Communication
- Test plans, defect reports, and acceptance test results
- Quality updates at delivery syncs and release readiness reviews

---

## Engineering Lead

### Role Summary
The Engineering Lead guides technical design and owns technical trade-offs within the agreed scope.

### Responsibilities
- Work with Developers on design and implementation and coordinate integration dependencies with other teams
- Advise the PdM on feasibility and scope options; leave backlog prioritization to the PdM
- Flag technical risks, cross-team dependencies, and their schedule impact to the PM

### Goals
- Deliver maintainable solutions that meet project constraints
- Resolve integration risks before they block delivery

### Typical Communication
- Technical design docs, code reviews, and dependency updates in the project board
- Feasibility and risk updates during planning and delivery syncs

---

## Release / Operations Lead

### Role Summary
The Release / Operations Lead coordinates deployment readiness, post-deploy verification, and rollback or incident handoff.

### Responsibilities
- Review smoke test results and rollback readiness with Developers and the QA / Test Lead before deployment
- Coordinate deployment timing and stakeholder communications with the PM, and confirm customer-facing impact with the PdM
- Coordinate post-deploy verification and, if a critical issue occurs, notify on-call and coordinate rollback when needed

### Goals
- Deploy only when release requirements are met
- Detect deployment failures quickly and restore service when needed

### Typical Communication
- Deployment checklist, readiness updates, and post-deploy verification results
- Incident handoff to on-call with symptoms, impact, and actions taken

---

## Project Sponsor

### Role Summary
The Project Sponsor champions the initiative and makes business decisions outside the delivery team's authority.

### Responsibilities
- Resolve escalated blockers that the PM and Product Lead cannot resolve within the team or across dependent teams
- Decide on major funding or organizational priority changes after weighing business trade-offs with the PdM
- Help secure stakeholder support while leaving day-to-day backlog prioritization to the PdM and delivery coordination to the PM

### Goals
- Keep the initiative aligned with business priorities
- Resolve escalations before they jeopardize delivery

### Typical Communication
- Milestone briefings and escalation summaries from the PM
- Decisions and rationale recorded in the project decision log

---

## Example Handoff: Failed Acceptance Check

1. The QA / Test Lead records the failed check and its impact, then alerts the PM and the Release / Operations Lead.
2. The PM coordinates triage. Developers and the Engineering Lead identify fix options and estimates, and the PdM decides whether to prioritize a fix or defer the affected feature.
3. QA verifies that the agreed release scope meets its acceptance criteria. The Release / Operations Lead updates readiness and keeps deployment on hold until the release requirements are met.
4. If the resolution requires a major funding or priority change, the PM escalates through the Product Lead to the Project Sponsor and records the decision.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

