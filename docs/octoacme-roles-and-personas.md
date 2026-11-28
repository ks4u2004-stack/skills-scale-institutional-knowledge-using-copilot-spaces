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

### Interactions and Handoffs
- **Product Managers:** receive outcomes, priorities, and acceptance criteria; clarify trade-offs and feasibility.
- **Project Managers:** provide estimates, surface dependencies and delivery risks, and report progress.
- **Business Analyst / Requirements Lead:** receive clarified, testable requirements and hand off implementation questions.
- **UX/Design Lead:** implement agreed designs and validate technical feasibility and behavior.
- **QA/Testing:** provide testable increments and fix defects found during validation.
- **Security Lead:** address threats and remediate security findings.
- **Release Manager:** provide release readiness evidence and execute or support the deployment.
- **Operations/Support Lead:** hand off operational context, known issues, and monitoring needs.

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
- Make clear, data-informed prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

### Interactions and Handoffs
- **Project Managers:** align scope, timeline, capacity, and delivery risks.
- **Business Analyst / Requirements Lead:** provide desired outcomes and validate clarified requirements and acceptance criteria.
- **UX/Design Lead:** align customer needs with research, experience goals, and design decisions.
- **Developers and QA/Testing:** approve priority and outcomes, clarify scope, and validate delivered value.
- **Security Lead:** set acceptable risk boundaries and prioritize required controls.
- **Release Manager:** confirm scope and communicate go/no-go impact to stakeholders.
- **Operations/Support and Change/Training Leads:** define customer impact, rollout priorities, and adoption measures.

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

### Interactions and Handoffs
- **Product Managers:** maintain a shared view of scope, priorities, milestones, and success measures.
- **Developers and QA/Testing:** track commitments, dependencies, blockers, and acceptance status.
- **Business Analyst / Requirements Lead:** ensure requirements and decisions are captured in the delivery plan.
- **Release Manager:** coordinate delivery milestones, deployment windows, dependencies, and communication timing.
- **Security Lead:** ensure security work and unresolved findings are represented in plans and escalations.
- **Operations/Support Lead:** incorporate operational readiness and production risks.
- **Change/Training Lead:** align adoption plans and stakeholder communications with delivery milestones.

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness, deployment windows, rollback decisions, and stakeholder notifications. This role connects delivery status to a controlled and observable release.

### Responsibilities
- Maintain a release calendar and coordinate deployment windows
- Confirm that acceptance criteria, CI, security checks, rollback plans, and smoke tests are complete
- Coordinate staging and production deployment activities
- Facilitate go/no-go, rollback, and incident escalation decisions
- Prepare and distribute release notes and stakeholder notifications

### Goals
- Deliver releases with minimal disruption and clear rollback options
- Make readiness and release status visible to all stakeholders
- Improve repeatability and reduce release-day surprises

### Typical Communication
- Pre-release readiness reviews
- Go/no-go and deployment coordination calls
- Release status, incident, and rollback communications

### Interactions and Handoffs
- **Project Manager:** receives the delivery schedule and risks; returns release dependencies, windows, and status.
- **Product Manager:** confirms scope, priority, and customer-impact implications; hands off approved release scope.
- **Developers:** receive deployment artifacts, build and rollback details, and technical support.
- **QA/Testing:** receive acceptance and smoke-test evidence before recommending readiness.
- **Security Lead:** confirm that required security reviews and unresolved findings are addressed.
- **Operations/Support Lead:** hand over runbooks, monitoring, known issues, and support coverage.
- **Change/Training Lead:** coordinate timing for communications, documentation, and training.

### Lifecycle Participation
- **Initiation/Planning:** identify release constraints, dependencies, and approval needs.
- **Execution:** track readiness and prepare deployment and rollback plans.
- **Release:** coordinate deployment, verification, rollback, and notifications.
- **Retrospective:** capture release and incident lessons as improvement actions.

---

## Business Analyst / Requirements Lead

### Role Summary
The Business Analyst or Requirements Lead elicits and clarifies requirements, translating business outcomes into testable needs and actionable acceptance criteria.

### Responsibilities
- Facilitate requirement discovery with stakeholders
- Clarify assumptions, scope, dependencies, and edge cases
- Translate outcomes into testable user and system requirements
- Maintain traceability from requirements to backlog items and acceptance tests
- Resolve requirement ambiguity through the delivery lifecycle

### Goals
- Ensure work is based on clear, agreed, and testable needs
- Reduce rework caused by ambiguous or conflicting requirements
- Improve alignment between stakeholder intent and delivered behavior

### Typical Communication
- Requirement workshops and backlog refinement
- User stories, process flows, and acceptance-criteria reviews
- Clarification sessions with delivery and stakeholder teams

### Interactions and Handoffs
- **Product Manager:** receives outcome priorities and success measures; hands back clarified requirements and trade-offs.
- **Stakeholders:** elicit needs, constraints, and decisions, then confirm shared understanding.
- **Developers:** translate approved requirements into implementable increments and clarify edge cases.
- **QA/Testing:** hand off testable scenarios and acceptance criteria; help validate coverage.
- **UX/Design Lead:** share user needs and workflow constraints for research and design.
- **Project Manager:** provide requirement dependencies, decisions, and change impacts.

### Lifecycle Participation
- **Initiation:** clarify the problem, stakeholders, and initial success measures.
- **Planning:** convert outcomes into prioritized and testable backlog items.
- **Execution:** resolve requirement questions and keep acceptance criteria aligned.
- **Release:** confirm that delivered behavior matches agreed requirements.
- **Retrospective:** identify requirement gaps or changes that caused rework.

---

## UX/Design Lead

### Role Summary
The UX/Design Lead owns usability and user experience decisions, including consistency, research, design quality, and usability validation.

### Responsibilities
- Conduct or guide user research and usability analysis
- Define interaction patterns, prototypes, and design specifications
- Ensure accessibility and consistent user experience
- Review feasibility and validate implemented experiences
- Identify usability risks and recommend mitigations

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Connect design decisions to customer and product outcomes
- Reduce usability rework through early collaboration

### Typical Communication
- Design critiques and research readouts
- Prototypes and interaction specifications
- Feasibility and usability reviews with delivery teams

### Interactions and Handoffs
- **Product Manager:** align experience decisions with outcomes, priorities, and success metrics.
- **Business Analyst / Requirements Lead:** validate workflows and translate user needs into design scenarios.
- **Developers:** provide specifications and assets, then review implementation feasibility and fidelity.
- **QA/Testing:** define usability and accessibility acceptance checks.
- **Stakeholders:** communicate design decisions and validate context or policy needs.
- **Change/Training Lead:** provide concepts and assets needed for adoption materials.

### Lifecycle Participation
- **Initiation:** identify customer and usability risks.
- **Planning:** define experience scope and validation approach.
- **Execution:** produce and refine designs while reviewing implementation.
- **Release:** participate in usability and readiness checks.
- **Retrospective:** assess user feedback and experience improvements.

---

## Security Lead

### Role Summary
The Security Lead establishes security requirements, reviews threats and findings, and coordinates security response across the project.

### Responsibilities
- Define applicable security standards and requirements
- Facilitate threat modeling and security architecture reviews
- Prioritize vulnerabilities and verify remediation evidence
- Coordinate security incidents and required escalations
- Advise the team on security risk and residual risk

### Goals
- Prevent avoidable security exposure
- Ensure security controls are testable and delivered consistently
- Improve detection and response readiness

### Typical Communication
- Threat-model and security review sessions
- Vulnerability and remediation status reports
- Incident coordination and security escalations

### Interactions and Handoffs
- **Developers:** provide security requirements and review implementation decisions and fixes.
- **QA/Testing:** define security test coverage and verify findings.
- **Product Manager:** help prioritize security work and accept residual risk where authorized.
- **Project Manager:** ensure security activities, dependencies, and unresolved risks are tracked.
- **Release Manager:** approve security readiness or identify blocking findings before release.
- **Operations/Support Lead:** share monitoring needs and incident signals.
- **Stakeholders:** escalate material risk and required decisions.

### Lifecycle Participation
- **Initiation:** identify regulatory, privacy, and security constraints.
- **Planning:** add threat-modeling and security testing to the plan.
- **Execution:** review findings and validate remediation.
- **Release:** participate in readiness checks and incident escalation.
- **Retrospective:** assess incidents and improve controls or practices.

---

## Operations/Support Lead

### Role Summary
The Operations/Support Lead represents operational readiness, production support, observability, and customer impact throughout the project lifecycle.

### Responsibilities
- Identify operational dependencies and support requirements
- Define monitoring, alerting, runbook, and on-call needs
- Assess production and customer impact
- Coordinate support readiness and known-issue communication
- Feed production trends and incident feedback into planning

### Goals
- Make changes safe and observable in production
- Reduce mean time to detect and resolve issues
- Ensure customers and support teams receive accurate, timely guidance

### Typical Communication
- Operational readiness reviews
- Support readiness and known-issue briefings
- Production metrics, incident, and customer-impact updates

### Interactions and Handoffs
- **Project Manager:** provide operational dependencies and readiness risks.
- **Release Manager:** deliver runbooks, support coverage, monitoring, rollback expectations, and handoff status.
- **Product Manager:** provide customer-impact evidence and prioritize operational improvements.
- **Developers:** receive operational requirements and hand back instrumentation, diagnostics, and fixes.
- **QA/Testing:** validate operational scenarios and failure handling.
- **Security Lead:** coordinate security monitoring and incident response.
- **Change/Training Lead:** share customer and support impacts for communications and training.

### Lifecycle Participation
- **Initiation:** identify production constraints and support impact.
- **Planning:** include monitoring, runbooks, capacity, and support needs.
- **Execution:** validate observability and operational workflows.
- **Release:** staff and monitor the release and support incident response.
- **Retrospective:** contribute production evidence and improvement actions.

---

## Change/Training Lead

### Role Summary
The Change/Training Lead enables adoption through stakeholder communications, documentation, training, and rollout planning.

### Responsibilities
- Assess stakeholder and customer impact
- Plan communication and training activities
- Create or coordinate user-facing documentation and enablement materials
- Define rollout, feedback, and adoption measures
- Coordinate with support teams on frequently asked questions and known issues

### Goals
- Increase readiness and successful adoption
- Provide accurate, consistent, and timely information
- Reduce avoidable support demand and transition disruption

### Typical Communication
- Change impact assessments and communication plans
- Training sessions and documentation reviews
- Stakeholder updates and adoption measurements

### Interactions and Handoffs
- **Product Manager:** receive outcome, scope, and customer-impact decisions; return adoption feedback.
- **Project Manager:** align training and communications with milestones and dependencies.
- **Release Manager:** coordinate release timing, notices, and support availability.
- **UX/Design Lead:** receive final workflows and approved assets for enablement materials.
- **Operations/Support Lead:** incorporate known issues, support guidance, and customer themes.
- **Stakeholders:** deliver communications and collect adoption or policy feedback.
- **Developers and QA/Testing:** verify that documented behavior matches tested implementation.

### Lifecycle Participation
- **Initiation:** identify impacted audiences and change risks.
- **Planning:** build communication, documentation, training, and rollout plans.
- **Execution:** develop and test enablement materials.
- **Release:** deliver communications and training and monitor adoption.
- **Retrospective:** evaluate adoption outcomes and capture feedback.

---

## Responsibility Boundaries for Release and Incident Decisions

The following concise matrix clarifies primary ownership while preserving cross-functional accountability. “A” means accountable, “R” means responsible, “C” means consulted, and “I” means informed. One person or role should normally hold each accountable decision, while smaller teams may assign multiple roles to one person.

| Activity | Product Manager | Project Manager | Release Manager | Developers / QA | Security Lead | Operations / Support | Change / Training |
|---|---|---|---|---|---|---|---|
| Define release scope | A/R | C | C | C | C | C | C |
| Confirm delivery and acceptance readiness | C | R | C | A/R | C | C | I |
| Coordinate release plan and window | C | A/R | R | C | C | C | C |
| Declare go/no-go for a planned release | C | C | A/R | C | C | C | I |
| Approve rollback or rollback contingency | C | C | A/R | R | C | R | I |
| Coordinate incident response | C | R | R | R | C/A for security incidents | A/R for production service | I |
| Notify stakeholders of release or impact | C | R | A/R | I | C | C | R |
| Capture post-release or incident actions | C | A/R | R | R | R | R | C |

### Boundary Guidance
- Scope decisions remain with the Product Manager, while the Release Manager owns release execution and readiness coordination.
- A planned go/no-go is recommended by delivery, QA, security, and operations evidence, with the Release Manager accountable for the final release coordination decision within the project's authority model.
- Rollback authority should be documented before release. In production incidents, the on-call or incident commander has immediate authority to stop traffic or roll back to protect users; the Release Manager coordinates execution and communications, and the Project Manager tracks follow-up.
- Security incidents follow the security incident runbook and Security Lead authority for security containment and escalation.
- If a team is too small to fill every role, combine roles explicitly and document the accountable person for each decision.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign a named person or role at project initiation where that role is applicable; for small projects, document combined responsibilities and retain clear decision boundaries.
