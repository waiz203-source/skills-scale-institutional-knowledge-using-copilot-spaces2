# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## UX / Product Designer

### Role Summary
UX / Product Designers own user experience and interaction design. They translate customer and business needs into flows, prototypes, and accessible experiences.

### Responsibilities
- Conduct or partner on customer and usability research
- Define user journeys, flows, wireframes, prototypes, and interaction specifications
- Set accessibility, usability, and interaction requirements
- Validate designs and usability with users and delivery teams

### Goals
- Improve task success, usability, and accessibility
- Reduce rework caused by unclear or untested interactions
- Deliver designs that meet customer needs and technical constraints
- Account for results using agreed usability, accessibility, and design-rework measures, with baselines and targets recorded in the project plan

### Typical Communication
- Discovery workshops and usability testing
- User journeys, prototypes, design specifications, and handoff notes
- Design reviews and accessibility critiques

### Key Interactions and Handoffs
- **Product Managers:** Partner on problem framing, user evidence, prioritization, and success measures.
- **Developers:** Agree on feasibility, implementation details, responsive behavior, and accessibility acceptance criteria.
- **Project Managers:** Surface design dependencies, review impacts on scope, and align design milestones with delivery plans.

### Decision and Escalation Boundaries
The designer owns interaction and experience decisions within agreed product direction. Scope and priority changes are escalated to the Product Manager; delivery impacts or unresolved dependencies are escalated to the Project Manager. Accessibility or usability risks that cannot be resolved within the team are raised to the appropriate product or engineering leadership.

---

## Quality Assurance / Test Engineer

### Role Summary
Quality Assurance / Test Engineers own test strategy and quality assurance activities. They help teams build confidence that changes meet functional, usability, and operational acceptance criteria.

### Responsibilities
- Develop test plans, test cases, and risk-based coverage
- Automate and execute validation activities
- Verify acceptance criteria and report defects and quality risks
- Recommend quality gates and contribute to defect prevention

### Goals
- Detect defects early and reduce escaped defects
- Improve automated and manual test coverage
- Provide timely, evidence-based release readiness assessments
- Report defect escape rate, coverage, and test-cycle status against team targets in the quality report

### Typical Communication
- Test plans, test reports, and defect evidence
- QA reviews in planning and defect triage
- Quality risks and release-readiness updates

### Key Interactions and Handoffs
- **Developers:** Coordinate testability, reproduce defects, and prevent recurring failure modes.
- **Product Managers:** Clarify acceptance criteria and advise on customer or business risk.
- **Project Managers:** Communicate quality gates, testing dependencies, and schedule impacts.

### Decision and Escalation Boundaries
QA owns test strategy and the assessment of whether acceptance criteria have been demonstrated. It does not unilaterally change scope or accept unresolved product risks. Severity and release decisions that exceed the team's agreed thresholds are escalated to Product and Project Managers with engineering and stakeholder input.

---

## Security Lead / Security Engineer

### Role Summary
Security Leads or Engineers own threat modeling, security requirements, and security-risk guidance. They help teams prevent, detect, and remediate security vulnerabilities.

### Responsibilities
- Facilitate threat modeling and identify security requirements
- Review designs and changes for security risks
- Coordinate security testing and vulnerability remediation
- Advise teams on compliance, incident, and risk trade-offs

### Goals
- Reduce security vulnerabilities and attack surface
- Ensure required controls and compliance expectations are met
- Improve remediation speed and security readiness
- Track open findings, severity, remediation age, and policy exceptions against agreed thresholds

### Typical Communication
- Threat models and security review findings
- Risk assessments and remediation guidance
- Security approvals and release-risk updates

### Key Interactions and Handoffs
- **Developers:** Review secure implementation patterns and verify vulnerability fixes.
- **Product Managers:** Explain risk trade-offs and compliance or customer-impact constraints.
- **Project Managers:** Track critical findings, dependencies, deadlines, and go/no-go blockers.

### Decision and Escalation Boundaries
Security owns security requirements and risk ratings within the organization's policies. Product Managers approve business trade-offs, while accountable engineering or organizational leaders decide whether to accept residual critical risk. Security concerns that block release or conflict with policy are escalated through the Project Manager and relevant leadership.

---

## Release Manager / Release Engineer

### Role Summary
Release Managers or Engineers own release planning and execution. They coordinate deployment readiness, approvals, runbooks, rollback procedures, and release communication.

### Responsibilities
- Create and maintain release plans and deployment checklists
- Verify runbooks, rollback plans, and operational readiness
- Coordinate approvals and release windows
- Communicate release status, outcomes, and follow-up actions

### Goals
- Produce predictable, repeatable, low-risk releases
- Reduce deployment failures and recovery time
- Ensure every release has clear ownership and rollback readiness
- Report deployment success, rollback frequency, and recovery time against agreed release targets

### Typical Communication
- Release plans, checklists, and runbooks
- Go/no-go meetings and deployment status
- Release announcements and rollback communications

### Key Interactions and Handoffs
- **Developers:** Obtain deployable artifacts, configuration, validation evidence, and rollback readiness.
- **Product Managers:** Confirm release scope and stakeholder-facing messaging.
- **Project Managers:** Align schedules and dependencies, track risks, and coordinate go/no-go decisions.

### Decision and Escalation Boundaries
The release owner controls the release process and may pause a release for missing readiness evidence or an unmitigated release blocker. Scope and stakeholder messaging are decided with the Product Manager; schedule and cross-team dependencies are coordinated with the Project Manager. Residual risk acceptance follows the organization's agreed release authority.

---

## Stakeholder / Customer Representative

### Role Summary
Stakeholder / Customer Representatives provide domain knowledge and represent customer, operational, or business needs. They validate requirements and provide timely feedback on prototypes and increments.

### Responsibilities
- Explain real workflows, constraints, and desired outcomes
- Validate requirements and prioritization assumptions
- Participate in reviews of prototypes and working increments
- Surface stakeholder impacts and unresolved questions

### Goals
- Ensure solutions address real customer and operational needs
- Improve requirement accuracy and reduce late-stage discovery
- Build shared understanding across delivery and stakeholder groups
- Capture feedback timeliness and requirement-validation status in decision or research records

### Typical Communication
- Discovery sessions and feedback reviews
- Requirement and scenario validation
- Stakeholder updates and decision responses

### Key Interactions and Handoffs
- **Product Managers:** Provide discovery input and validate priority and outcomes.
- **Project Managers:** Clarify expectations, change impacts, and stakeholder commitments.
- **Developers:** Answer scenario and domain questions and validate implementation behavior.

### Decision and Escalation Boundaries
Representatives provide requirements and feedback but do not replace the Product Manager's prioritization authority or the delivery team's technical ownership. Disagreements, policy constraints, or unbounded requests are escalated to the Product Manager and Project Manager for a documented decision.

---

## Support / Operations Representative

### Role Summary
Support / Operations Representatives provide operational readiness and production-support perspectives. They help teams define observability, support, and incident requirements.

### Responsibilities
- Define support, monitoring, logging, and operational needs
- Assist with incident readiness and escalation planning
- Capture recurring customer issues and operational trends
- Support rollout planning and feedback on production behavior

### Goals
- Improve production readiness and mean time to recovery
- Reduce support volume and recurring operational issues
- Keep customer impact and operational constraints visible
- Report support trend, operational incident recovery time, and readiness gaps against agreed targets

### Typical Communication
- Operational readiness reviews and support handoffs
- Runbooks, dashboards, alerts, and escalation matrices
- Incident retrospectives and support trend reports

### Key Interactions and Handoffs
- **Developers:** Define observability and diagnostics and coordinate incident fixes.
- **Product Managers:** Escalate customer-impact trends and inform priority decisions.
- **Project Managers:** Coordinate rollout readiness, support plans, and escalations.

### Decision and Escalation Boundaries
Operations owns operational readiness recommendations and escalation execution. It does not change product scope or technical implementation independently. Unresolved readiness gaps or severe customer-impact risks are escalated to the Project Manager and Product Manager, with incident authority following the organization's operating procedures.

---

## Persona Interaction Matrix

| Persona | Primary handoff with existing roles | Main decision or escalation boundary |
| --- | --- | --- |
| UX / Product Designer | Product Manager defines the problem and priority; Developer assesses feasibility and implementation; Project Manager coordinates scope and milestones | Experience decisions stay with the designer within approved direction; priority and delivery-impact changes escalate as appropriate |
| Quality Assurance / Test Engineer | Developer on defects and testability; Product Manager on acceptance and customer risk; Project Manager on quality gates | QA assesses evidence and quality risk; unresolved scope or release-risk decisions escalate to product and release authorities |
| Security Lead / Security Engineer | Developer on fixes; Product Manager on risk trade-offs; Project Manager on release blockers | Security sets requirements and risk ratings; residual-risk and release decisions follow organizational authority |
| Release Manager / Release Engineer | Developer on artifacts and rollback; Product Manager on scope and messaging; Project Manager on schedule and go/no-go | Release owner can stop release for readiness blockers; scope and residual risk follow assigned product and leadership authority |
| Stakeholder / Customer Representative | Product Manager on prioritization; Project Manager on expectations and change impact; Developer on scenarios | Provides domain validation, not final priority or technical decisions; unresolved conflicts escalate to Product Manager and Project Manager |
| Support / Operations Representative | Developer on observability and fixes; Product Manager on impact priority; Project Manager on rollout and escalation | Owns operational readiness and escalation execution; product scope and technical changes escalate through appropriate leads |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

