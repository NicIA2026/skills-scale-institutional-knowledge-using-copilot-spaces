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
Release Managers coordinate release readiness and ensure deployments are controlled, observable, and reversible. They bring delivery, quality, operations, and stakeholder timelines together for a successful release.

### Responsibilities
- Plan deployment windows and release sequencing
- Confirm release notes, smoke tests, rollback plans, and required approvals
- Coordinate go/no-go decisions and post-deployment verification
- Communicate release status, risks, and timing to stakeholders

### Goals
- Reduce deployment risk and release disruption
- Make release readiness and ownership visible
- Enable fast, coordinated recovery from failed releases

### Typical Communication
- Release planning and go/no-go reviews
- Deployment status updates and release announcements
- Incident coordination with operations and support teams

### Interactions with Existing Roles
- With Project Managers, align schedules, dependencies, and release risks.
- With Developers, confirm merged changes, deployment procedures, and rollback readiness.
- With QA/Testing, verify smoke-test and acceptance requirements are complete.
- With Product Managers and Stakeholders, communicate scope, timing, and customer impact.

---

## QA Leads / Test Managers

### Role Summary
QA Leads define and coordinate the quality strategy across projects. They establish test coverage, quality gates, and defect priorities while supporting teams with testability and acceptance guidance.

### Responsibilities
- Define test plans and automated, integration, and end-to-end test scope
- Establish quality gates and acceptance-validation approaches
- Prioritize defects and coordinate remediation activities
- Assess quality risks and report readiness

### Goals
- Prevent defects from reaching production
- Provide consistent, evidence-based quality decisions
- Improve testability and confidence in delivery

### Typical Communication
- Test planning and defect triage
- Quality-risk reviews during planning and execution
- Release-readiness sign-off

### Interactions with Existing Roles
- With Product Managers, clarify acceptance criteria and customer impact.
- With Developers, review testability, reproduce defects, and plan regression coverage.
- With Project Managers, report quality risks, dependencies, and release readiness.
- With Release Managers, confirm required validation before deployment.

---

## UX / Product Design Leads

### Role Summary
UX and Product Design Leads represent users in discovery and delivery. They define usable, accessible experiences and align design decisions with product outcomes and implementation constraints.

### Responsibilities
- Lead user research and translate findings into design requirements
- Create workflows, prototypes, interaction patterns, and accessibility specifications
- Review implementations for visual and experience consistency
- Identify usability risks and validate design decisions

### Goals
- Improve usability, accessibility, and customer value
- Align delivered experiences with validated user needs
- Reduce rework caused by late discovery or unclear design intent

### Typical Communication
- Discovery and design reviews
- Acceptance-criteria and usability workshops
- Cross-functional implementation reviews

### Interactions with Existing Roles
- With Product Managers, shape outcomes, prioritize user needs, and validate solutions.
- With Developers, define feasible interaction patterns and resolve implementation questions.
- With QA/Testing, identify usability and accessibility acceptance checks.
- With Stakeholders, communicate design rationale and gather validated feedback.

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts refine stakeholder needs into clear, traceable requirements. They help teams understand workflows, dependencies, edge cases, and the intended business outcome.

### Responsibilities
- Gather and analyze stakeholder requirements
- Document workflows, rules, assumptions, and edge cases
- Maintain traceability from requirements to backlog items and acceptance criteria
- Facilitate requirement decisions and resolve ambiguities

### Goals
- Improve requirement completeness and consistency
- Reduce misunderstandings and scope churn
- Make acceptance and delivery evidence easier to trace

### Typical Communication
- Stakeholder workshops and requirement reviews
- Backlog refinement and acceptance-criteria workshops
- Dependency and scope discussions

### Interactions with Existing Roles
- With Product Managers, clarify scope, prioritization, and measurable outcomes.
- With Stakeholders, validate needs and capture decisions.
- With Developers, explain business rules and resolve implementation questions.
- With QA/Testing, align test scenarios and acceptance evidence with requirements.
- With Project Managers, surface requirement risks, dependencies, and unresolved decisions.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads define security, privacy, and regulatory expectations for delivery. They help teams identify and manage risks without blocking appropriate, measured delivery.

### Responsibilities
- Define applicable security and compliance requirements
- Review threat models, controls, and security-sensitive designs
- Coordinate security validation and required evidence
- Communicate exceptions and remediation priorities

### Goals
- Reduce exposure to security and compliance risk
- Embed controls and evidence into the delivery lifecycle
- Ensure timely resolution of unacceptable risks

### Typical Communication
- Threat-model and risk reviews
- Security-gate and compliance-readiness reviews
- Incident and remediation coordination

### Interactions with Existing Roles
- With Developers, review secure implementation choices and remediation work.
- With QA/Testing, define security test coverage and validation evidence.
- With Release Managers, confirm required security gates before deployment.
- With Project Managers, track compliance risks, decisions, and schedule impacts.
- With Stakeholders, communicate risk posture and required approvals.

---

## Support / Customer Success Leads

### Role Summary
Support and Customer Success Leads represent operational and customer experience needs. They prepare customer-facing teams, surface recurring issues, and return real-world feedback to delivery teams.

### Responsibilities
- Assess support readiness and document known issues or operational guidance
- Prepare support and customer communications for releases
- Collect and summarize adoption feedback and recurring customer problems
- Coordinate issue escalation and customer-impact information

### Goals
- Improve customer readiness and resolution time
- Reduce avoidable support impact from releases
- Ensure customer evidence informs product decisions

### Typical Communication
- Release-readiness and support handoffs
- Customer-feedback and issue-trend reviews
- Incident updates and post-release follow-up

### Interactions with Existing Roles
- With Product Managers, provide customer needs, adoption feedback, and prioritization evidence.
- With Release Managers, prepare release notes and support coverage.
- With Developers and QA/Testing, clarify known issues and validate fixes.
- With Project Managers, report customer-impact risks and escalation dependencies.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads ensure projects measure the outcomes they intend to achieve. They define metrics, instrumentation needs, experiments, and evidence for decision-making.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate event and data quality requirements
- Design experiments and reporting views
- Interpret results and communicate findings

### Goals
- Establish reliable evidence for decisions
- Detect unexpected customer or system effects
- Improve measurement of project outcomes

### Typical Communication
- Metric and instrumentation reviews
- Experiment and dashboard planning
- Outcome reviews and stakeholder reporting

### Interactions with Existing Roles
- With Product Managers, define outcomes, hypotheses, and prioritization evidence.
- With Developers, specify event, logging, and data-pipeline requirements.
- With QA/Testing, validate instrumentation and data quality.
- With Project Managers and Stakeholders, report progress, risks, and outcome evidence.

---

## Operations / Site Reliability Leads

### Role Summary
Operations and Site Reliability Leads ensure services are observable, scalable, supportable, and recoverable in production.

### Responsibilities
- Define operational readiness, capacity, and availability requirements
- Establish monitoring, alerting, dashboards, and runbooks
- Coordinate incident response and operational follow-up
- Identify reliability risks and define mitigations

### Goals
- Improve service reliability and recovery time
- Make production health visible
- Reduce operational surprises during and after release

### Typical Communication
- Operational-readiness and capacity reviews
- Release and incident coordination
- Reliability-risk and post-incident reviews

### Interactions with Existing Roles
- With Developers, agree on observability, resilience, and remediation requirements.
- With Release Managers, validate deployment and rollback readiness.
- With QA/Testing, define reliability and failure-mode validation.
- With Project Managers, track operational risks and escalation needs.
- With Support Leads, align incident routing and customer communications.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign one accountable person to each role when that capability is needed. In smaller teams, one person may hold multiple roles, but the responsibilities and handoffs should remain explicit.

