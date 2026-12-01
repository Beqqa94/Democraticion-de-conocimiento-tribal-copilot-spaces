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

## Additional Delivery and Governance Personas

These personas provide specialist ownership that complements the core roles above. A person may hold more than one persona on a small team, but the decision boundaries remain distinct: Product Managers own product direction and priority, Project Managers own delivery coordination and project-level plans, and specialists own recommendations and decisions within their stated domain. Material cross-functional trade-offs and risks are made visible to the appropriate accountable leads.

### Engineering Lead / Technical Lead

#### Role Summary
Owns technical direction and architecture for the delivery scope, translating product needs into a feasible, secure, and maintainable implementation approach.

#### Responsibilities
- Lead system design and document significant technical decisions and trade-offs
- Coordinate implementation approach and technical dependencies across Developers
- Assess feasibility, complexity, technical risk, and proposed mitigations
- Partner with QA/Testing to make solutions testable and observable
- Surface delivery-impacting technical risks and dependency changes early

#### Goals
- Keep architecture aligned with product needs and engineering standards
- Enable predictable implementation with manageable technical risk
- Support maintainability, reliability, and effective test coverage

#### Typical Communication
- Design reviews, technical planning, and engineering syncs
- Architecture decision records, diagrams, and dependency notes
- Risk and feasibility updates with the Product Manager and Project Manager

#### Interaction with Existing Roles
- Partners with the Product Manager on feasibility and technical trade-offs without taking over roadmap or priority decisions
- Guides Developers on design and implementation while leaving day-to-day coding ownership with them
- Works with QA/Testing on testability, environments, and technical acceptance considerations
- Shares dependencies, estimates, and technical risks with the Project Manager for schedule and plan coordination
- Explains material options and impacts to stakeholders through the Product Manager or Project Manager as appropriate

#### Decision Boundaries
Owns technical design choices within agreed product goals and engineering constraints. Recommends scope or sequencing changes when technical risk warrants them; escalates material cost, schedule, security, or product trade-offs to the Product Manager and Project Manager. Does not independently change product priorities or project commitments.

### UX/Design Lead

#### Role Summary
Represents user needs and interaction quality by leading user research and experience design for the delivery scope.

#### Responsibilities
- Plan or coordinate user research and synthesize relevant findings
- Create and maintain user flows, interaction designs, and prototypes
- Define usability considerations and design acceptance criteria
- Validate designs with users or other appropriate evidence
- Partner with Developers and QA/Testing to preserve intended experience in implementation

#### Goals
- Deliver accessible, coherent experiences that address validated user needs
- Reduce usability issues through early feedback and iteration
- Make design decisions traceable to research and product outcomes

#### Typical Communication
- Research readouts, design critiques, and usability reviews
- Design files, prototypes, and documented interaction or accessibility requirements
- Regular alignment with Product Managers and implementation teams

#### Interaction with Existing Roles
- Partners with the Product Manager to align user insights and experience options with desired outcomes and priorities
- Works with Developers to clarify behavior, edge cases, and feasible implementation details
- Collaborates with QA/Testing on usability and accessibility acceptance checks
- Shares research implications and design dependencies with the Project Manager to support planning
- Presents user evidence and design rationale to stakeholders, while the Product Manager retains product prioritization accountability

#### Decision Boundaries
Owns design methods, artifacts, and interaction recommendations within the agreed product direction. Recommends experience trade-offs and escalates conflicts with scope, feasibility, accessibility, or policy requirements to the Product Manager and relevant leads. Does not own roadmap priority or delivery dates.

### Release Manager

#### Role Summary
Coordinates release planning and deployment readiness so that approved changes can be delivered safely with clear ownership and communication.

#### Responsibilities
- Maintain the release plan, milestones, and readiness checklist
- Coordinate release dependencies, approvals, and go/no-go inputs
- Track deployment, rollback, and verification plans with technical owners
- Confirm QA/Testing results and operational readiness are represented
- Coordinate launch communications and capture release outcomes or follow-ups

#### Goals
- Make release status and ownership transparent
- Avoid preventable deployment issues through readiness checks
- Ensure releases have clear verification, rollback, and support arrangements

#### Typical Communication
- Release planning and readiness reviews
- Release calendar, checklist, change notes, and deployment status
- Launch coordination channels with engineering, QA/Testing, Support, and stakeholders

#### Interaction with Existing Roles
- Works with the Project Manager to align release milestones with the project schedule and communicate changes
- Coordinates with the Engineering Lead and Developers on technical readiness, deployment steps, and rollback plans
- Confirms verification status and unresolved quality risks with QA/Testing
- Partners with Support / Operations on runbooks, monitoring, and customer-facing readiness
- Aligns stakeholder communications with the Project Manager and Product Manager; the Product Manager owns product messaging and outcome context

#### Decision Boundaries
Owns the release coordination process and readiness visibility, but does not unilaterally approve product scope or accept unresolved technical, quality, or operational risk. A go/no-go decision follows the team's agreed governance and is escalated to accountable leads when risk or policy thresholds are exceeded.

### Scrum Master / Delivery Facilitator

#### Role Summary
Facilitates team ceremonies and healthy delivery practices, helping the team identify impediments and improve its way of working.

#### Responsibilities
- Facilitate planning, standups, retrospectives, and other agreed team sessions
- Help make impediments, workflow bottlenecks, and dependencies visible
- Support the team in maintaining clear working agreements and flow
- Encourage continuous improvement and follow up on agreed actions
- Help the team communicate risks and decisions through appropriate channels

#### Goals
- Make team collaboration and delivery flow more effective
- Reduce time impediments remain unresolved
- Turn retrospective insights into practical improvement actions

#### Typical Communication
- Team ceremonies, working agreements, and retrospective notes
- Impediment and improvement-action tracking
- Coordination with the Project Manager and delivery team on process concerns

#### Interaction with Existing Roles
- Collaborates with the Project Manager on facilitation and impediments while the Project Manager remains accountable for project plans, schedules, risks, and status reporting
- Helps Developers, QA/Testing, and other delivery contributors improve coordination without directing their domain decisions
- Works with the Product Manager to keep refinement and planning conversations connected to product priorities
- Helps surface stakeholder or cross-team blockers to the Project Manager for coordination

#### Decision Boundaries
Owns facilitation techniques and supports team process improvements. Recommends changes to working agreements and escalates systemic blockers, but does not own product priorities, project commitments, staffing, or delivery team performance decisions.

### Security / Compliance Lead

#### Role Summary
Identifies applicable security, privacy, and compliance needs and coordinates specialist review so risks are addressed during delivery rather than after release.

#### Responsibilities
- Identify relevant security and compliance requirements with appropriate subject-matter experts
- Advise on threat modeling, privacy considerations, and control requirements
- Coordinate or perform security and compliance reviews within their remit
- Help Developers and QA/Testing define security checks and evidence
- Track findings, remediation owners, exceptions, and unresolved risks

#### Goals
- Identify and address material security or compliance risks early
- Make required controls and evidence clear to the delivery team
- Ensure unresolved findings reach accountable decision-makers before release

#### Typical Communication
- Security and compliance reviews, threat-model sessions, and risk assessments
- Findings, control mappings, remediation tracking, and approval records
- Direct escalation of significant risks to the Project Manager and Product Manager, with technical details to the Engineering Lead

#### Interaction with Existing Roles
- Advises Developers and the Engineering Lead on secure design and implementation options
- Partners with QA/Testing to include relevant security and compliance verification
- Works with the Product Manager to clarify product, user, and regulatory implications without taking over product prioritization
- Shares findings and delivery impact with the Project Manager for risk and schedule coordination
- Informs stakeholders and approvers through agreed governance channels when a risk or control decision requires their input

#### Decision Boundaries
Owns security and compliance assessments and recommendations within assigned expertise and policy. Can require escalation or formal review under applicable governance; exceptions and risk acceptance are made only by the designated accountable authority, not by the lead acting alone. Does not independently redefine product scope or delivery commitments.

### Support / Operations Lead

#### Role Summary
Represents production operations and customer support needs, contributing operational feedback before launch and helping teams respond to customer impact after launch.

#### Responsibilities
- Define or coordinate operational readiness needs, including monitoring, runbooks, and support procedures
- Share incident trends, customer impact, and production feedback with the delivery team
- Prepare support and operations teams for releases and known changes
- Coordinate incident triage and route issues to appropriate technical owners
- Feed post-launch learnings into product, reliability, and process improvements

#### Goals
- Improve production readiness and incident response
- Reduce time to identify, communicate, and resolve customer-impacting issues
- Ensure operational and support feedback informs future delivery decisions

#### Typical Communication
- Readiness reviews, operational handoffs, and support briefings
- Runbooks, incident records, monitoring dashboards, and customer-impact summaries
- Post-launch reviews with the Release Manager, Developers, QA/Testing, and Product Manager

#### Interaction with Existing Roles
- Partners with the Release Manager on launch readiness, support coverage, runbooks, and deployment communications
- Works with Developers and the Engineering Lead to triage incidents and provide operational context
- Collaborates with QA/Testing on incident reproduction, verification, and regression coverage
- Shares customer impact and recurring support themes with the Product Manager to inform outcomes and backlog prioritization
- Coordinates incident and delivery impacts with the Project Manager, who maintains project-level status and stakeholder coordination

#### Decision Boundaries
Owns operational readiness recommendations, support processes, and incident coordination within established procedures. Escalates service risks and customer impact to technical and product owners; does not independently reprioritize the product backlog or change release scope.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
