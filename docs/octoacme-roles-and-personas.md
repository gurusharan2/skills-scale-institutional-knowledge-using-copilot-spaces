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

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback planning, and release communications across delivery and operations teams.

### Responsibilities
- Maintain the release checklist and confirm that acceptance criteria, CI, security checks, and smoke tests are complete
- Schedule deployments and coordinate execution with delivery and support teams
- Document rollback and mitigation plans
- Communicate release status, notable changes, and post-release verification
- Coordinate incident response and recovery when a release causes or contributes to a production issue

### Decision and Accountability Boundaries
- The Release Manager coordinates release readiness and recommends go/no-go decisions.
- The Product Manager or team-defined approver owns scope or feature-go-live approval, while the Project Manager or incident commander owns escalation of schedule or delivery risks.
- Deployment authority and rollback approval follow the repository's or organization's runbook; the Release Manager does not bypass incident, security, or change-control requirements.

### Goals
- Deliver reliable releases with minimal customer impact
- Ensure clear ownership and repeatable deployment and rollback procedures
- Improve release predictability and operational readiness

### Typical Communication
- Release planning and go/no-go reviews
- Deployment windows and status updates
- Release notes and incident or rollback communications

### Interactions with Existing Roles
- Works with **Project Managers** on release schedules, dependencies, and stakeholder communications.
- Works with **Developers** to confirm implementation readiness, deployment steps, and release verification.
- Works with **Product Managers** to align release scope and customer-facing messaging.
- Works with **QA/Testing** to confirm that acceptance and smoke-test gates are satisfied.
- Works with **Stakeholders** and Support/Operations to ensure handoffs, support readiness, and incident escalation are prepared.

---

## Support Leads

### Role Summary
Support Leads represent customer and operational experience, provide feedback from incidents and support trends, and prepare support teams for releases.

### Responsibilities
- Collect and summarize recurring customer issues, support trends, and incident impacts
- Validate known-issue documentation, support runbooks, and escalation paths
- Provide operational readiness feedback before and after releases
- Coordinate communication between support teams and delivery teams
- Track feedback that informs fixes, workarounds, and product improvements

### Decision and Accountability Boundaries
- The Support Lead owns support-readiness recommendations and customer-impact reporting within the support organization.
- Support prioritizes incoming cases and incident communication, while Engineering owns fixes and the accountable delivery role owns release or rollback decisions.
- Material scope or priority changes are escalated to the Product Manager and Project Manager for their respective decisions.

### Goals
- Reduce customer impact and time to resolution
- Improve support readiness and consistency
- Ensure operational feedback reaches delivery and product decision-makers

### Typical Communication
- Support readiness reviews
- Incident updates and triage summaries
- Customer-impact reports and recurring-issue reviews

### Interactions with Existing Roles
- Works with **Product Managers** to communicate customer impact and help prioritize fixes or product improvements.
- Works with **Developers** on diagnosis, workarounds, fixes, and known-issue updates.
- Works with **Project Managers** on risk, incident, dependency, and escalation status.
- Works with **QA/Testing** to validate support scenarios and regression risks.
- Works with **Release Managers** on release communications, support handoffs, and rollback readiness.

---

## Security Leads

### Role Summary
Security Leads define security requirements, assess security risk, coordinate findings and remediation, and provide security guidance during delivery and release.

### Responsibilities
- Define applicable security requirements and compliance constraints
- Review threats, vulnerabilities, and security exceptions
- Coordinate security testing and remediation priorities
- Advise on risk acceptance and escalation
- Confirm that release security gates are complete or that documented exceptions are approved

### Decision and Accountability Boundaries
- The Security Lead defines security requirements and recommends remediation priority or risk acceptance.
- Security exceptions require approval through the organization's documented risk-acceptance process; Developers and Release Managers remain accountable for implementation and release controls.
- Critical security incidents follow the security incident runbook and are escalated to Security on-call rather than resolved only through normal delivery planning.

### Goals
- Reduce security and compliance risk
- Improve secure-by-default implementation and validation
- Make security decisions and remediation ownership visible

### Typical Communication
- Security and architecture reviews
- Vulnerability and risk triage
- Security sign-off or exception records

### Interactions with Existing Roles
- Works with **Developers** to define secure design and implementation requirements and review remediation.
- Works with **QA/Testing** to define security test coverage and validate fixes.
- Works with **Project Managers** to track security risks, dependencies, decisions, and escalations.
- Works with **Product Managers** to assess customer and business impact and prioritize remediation.
- Works with **Release Managers** to confirm security gates and coordinate incident or rollback decisions.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help teams use agreed delivery practices, run effective ceremonies, remove team-level impediments, and improve delivery flow.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and help resolve team-level blockers and process friction
- Protect the team from unnecessary interruptions and focus on agreed work
- Encourage transparent progress and continuous improvement
- Help teams inspect delivery outcomes and adapt their practices

### Decision and Accountability Boundaries
- The Scrum Master or Delivery Facilitator facilitates team processes and helps remove impediments but does not unilaterally prioritize work or change commitments.
- Scope and priority decisions remain with the Product Manager; delivery commitments and impediment escalations remain shared with the Project Manager and delivery team.
- Improvement actions should have a named owner and follow the team's normal review and approval process.

### Goals
- Improve team flow and predictability
- Reduce avoidable impediments and cycle time
- Strengthen team ownership and learning

### Typical Communication
- Sprint or iteration ceremonies
- Delivery flow and impediment reviews
- Retrospective action-item tracking

### Interactions with Existing Roles
- Works with **Project Managers** to coordinate dependencies, cross-team blockers, and delivery reporting.
- Works with **Product Managers** to clarify backlog readiness and stakeholder priorities.
- Works with **Developers** and **QA/Testing** to improve planning, flow, review quality, and team practices.
- Works with **Stakeholders** to keep expectations aligned and surface decisions that require escalation.

---

## Stakeholders / Executive Sponsors

### Role Summary
Stakeholders and Executive Sponsors provide strategic direction, confirm priorities and funding, approve major decisions, and resolve high-impact organizational constraints.

### Responsibilities
- Define or endorse business priorities and desired outcomes
- Provide resources or remove cross-organizational constraints
- Approve major scope, timeline, investment, or risk decisions
- Review progress and provide direction at agreed milestones
- Support escalation of issues that exceed team or delivery authority

### Decision and Accountability Boundaries
- The Stakeholder or Executive Sponsor sets strategic direction and approves major scope, funding, timeline, or organizational decisions.
- Sponsors do not replace the Product Manager's backlog decisions or the Project Manager's delivery and risk-management responsibilities.
- Day-to-day delivery decisions stay with the accountable delivery roles and are escalated only when authority or cross-organizational constraints require sponsor intervention.

### Goals
- Ensure projects remain aligned with strategic and customer outcomes
- Enable timely decisions and access to needed resources
- Maintain appropriate oversight without bypassing delivery ownership

### Typical Communication
- Milestone reviews and stakeholder updates
- Decision and escalation forums
- Progress, risk, and outcome summaries

### Interactions with Existing Roles
- Works with **Project Managers** to align milestones, risks, dependencies, resources, and escalation needs.
- Works with **Product Managers** to confirm priorities, outcomes, scope trade-offs, and success measures.
- Works with **Developers** and **QA/Testing** through delivery and product leads for feasibility, validation, and readiness information.
- Works with **Release Managers** and **Support Leads** when major decisions affect release timing or operational and customer impact.

---

## Business Analysts / Requirements Analysts

### Role Summary
Business Analysts and Requirements Analysts elicit and clarify requirements, validate workflows and edge cases, maintain requirement traceability, and help translate business needs into actionable specifications.

### Responsibilities
- Gather, analyze, and document stakeholder needs and constraints
- Clarify workflows, scenarios, data needs, and acceptance conditions
- Maintain traceability between requirements, backlog items, tests, and outcomes
- Facilitate requirement reviews and resolve ambiguity
- Validate that delivered solutions address the intended business need

### Decision and Accountability Boundaries
- The Business Analyst or Requirements Analyst owns requirement elicitation, documentation quality, and traceability.
- The Product Manager approves outcome and priority decisions; the delivery team decides implementation approach and the QA role approves test evidence against agreed acceptance criteria.
- Ambiguous or conflicting requirements are escalated to the Product Manager and relevant stakeholders for resolution rather than inferred by delivery work.

### Goals
- Reduce ambiguity and rework
- Improve requirement completeness and traceability
- Ensure delivered work remains aligned with business outcomes

### Typical Communication
- Requirement discovery and refinement sessions
- Process diagrams and requirement specifications
- Acceptance-criteria reviews and solution-validation sessions

### Interactions with Existing Roles
- Works with **Product Managers** to clarify outcomes, priorities, requirements, and trade-offs.
- Works with **Developers** to explain business workflows and resolve implementation questions.
- Works with **QA/Testing** to define scenarios, acceptance criteria, and validation coverage.
- Works with **Project Managers** to identify requirement-related risks, dependencies, and schedule impacts.
- Works with **Stakeholders** to validate needs and confirm requirement decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

