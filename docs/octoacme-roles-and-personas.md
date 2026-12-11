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

## Additional Project Delivery Personas

These personas make delivery-critical responsibilities visible. Assign them when the project needs the expertise; smaller projects may combine responsibilities, but should still name an owner for each relevant activity. These roles complement, rather than replace, the core ownership of Product Managers, Project Managers, and Developers.

### Scrum Master / Delivery Facilitator

#### Role Summary
Facilitates the team's delivery practices and helps the team resolve impediments. This role focuses on team flow and continuous improvement, while the Project Manager remains accountable for the overall plan, schedule, risks, and stakeholder reporting.

#### Responsibilities
- Facilitate agreed delivery ceremonies and keep them focused
- Help the team identify and remove impediments, escalating cross-team blockers when needed
- Encourage visibility of work, dependencies, and improvement actions
- Support effective backlog refinement and iteration planning without setting product priorities

#### Goals
- Improve collaboration and predictable flow of work
- Surface blockers early and help teams resolve them
- Enable continuous improvement without adding unnecessary process

#### Typical Communication
- Standups, planning, reviews, and retrospectives
- Impediment and dependency follow-ups with the Project Manager
- Backlog refinement with the Product Manager and Developers

#### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks and dependencies; does not take over project planning or stakeholder status ownership
- Works with the Product Manager to ensure the team understands priorities and acceptance criteria; product decisions remain with the Product Manager
- Helps Developers coordinate work and resolve team-level blockers
- Coordinates with QA/Testing to include validation needs in planning and surface quality blockers

### Engineering / Technical Lead

#### Role Summary
Provides technical direction for the solution and helps the engineering team make sound implementation decisions within the agreed product goals and project constraints.

#### Responsibilities
- Guide architecture, technical design, and engineering standards
- Identify technical dependencies, estimates, risks, and trade-offs
- Facilitate technical reviews and support knowledge sharing among Developers
- Ensure testability, maintainability, reliability, and appropriate documentation are considered

#### Goals
- Deliver a coherent, maintainable technical solution
- Identify and address technical risks early
- Help Developers make informed decisions and deliver effectively

#### Typical Communication
- Design discussions and code reviews
- Technical estimates and dependency updates with the Project Manager
- Feasibility and trade-off discussions with the Product Manager

#### Interactions with Existing Roles
- Advises the Project Manager on technical scope, estimates, dependencies, and delivery risks; the Project Manager owns the integrated plan and escalation
- Partners with the Product Manager to explain technical options and impacts; the Product Manager owns product priorities and outcome trade-offs
- Provides technical guidance to Developers, who remain responsible for implementing and testing their work
- Coordinates with QA/Testing on testability, environments, and technical defect resolution
- Consults Security/Compliance and Support/Operations representatives when design choices affect controls or operational readiness

### QA / Release Manager

#### Role Summary
Coordinates quality planning and release readiness so that verification and release responsibilities are explicit and evidence-based.

#### Responsibilities
- Define or coordinate test strategy and validation coverage with the team
- Track quality criteria, test results, defects, and unresolved release risks
- Coordinate release readiness checks, smoke tests, and post-deployment verification
- Provide a release readiness recommendation based on evidence and follow the project's release approval policy

#### Goals
- Detect quality issues early and reduce release risk
- Ensure acceptance criteria and required quality checks are verified
- Make release readiness and remaining risks transparent

#### Typical Communication
- Test plans, defect triage, and quality status
- Readiness reviews with the Project Manager and Product Manager
- Validation and release coordination with Developers and Support/Operations

#### Interactions with Existing Roles
- Works with the Product Manager to clarify acceptance criteria and confirm product validation needs
- Coordinates with Developers on testability, defect prioritization, and fixes; does not replace developer ownership of unit tests
- Shares test status, release dependencies, and readiness risks with the Project Manager, who coordinates the schedule and stakeholder communication
- Coordinates with Security/Compliance on required security checks and with Support/Operations on handoffs and post-release verification

### UX / Research Lead

#### Role Summary
Represents user needs through research and experience design, helping the team validate that proposed solutions are usable and accessible.

#### Responsibilities
- Plan or conduct appropriate user research and synthesize findings
- Create or guide user journeys, interaction designs, and usability validation
- Identify usability and accessibility considerations and communicate them to the team
- Bring user evidence into product decisions and acceptance criteria

#### Goals
- Ensure solutions address validated user needs
- Reduce usability gaps through early feedback
- Make experience and accessibility considerations visible during delivery

#### Typical Communication
- Research readouts and design reviews with the Product Manager
- Design specifications and usability feedback with Developers
- User-testing findings and acceptance discussions with QA/Testing

#### Interactions with Existing Roles
- Partners with the Product Manager to shape problem understanding and evaluate options; product scope and prioritization remain with the Product Manager
- Works with Developers and the Engineering / Technical Lead to assess feasibility and resolve design questions
- Coordinates with the Project Manager on research and review timing, dependencies, and stakeholder participation
- Aligns with QA/Testing on usability and accessibility validation where applicable

### Security / Compliance Lead

#### Role Summary
Advises the project on security, privacy, and compliance risks and the controls needed to meet applicable requirements. This role works with the organization's security and compliance functions rather than replacing them.

#### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Advise on threat modeling, control design, and risk mitigation
- Coordinate required reviews or assessments and track findings to resolution or documented acceptance
- Escalate security incidents through the established incident process and notify Security on-call when required

#### Goals
- Identify security and compliance risks early
- Ensure required controls and reviews are included in delivery plans
- Make residual risks and decisions visible to accountable owners

#### Typical Communication
- Risk and control reviews with the Engineering / Technical Lead and Project Manager
- Requirement discussions with the Product Manager
- Findings, mitigation plans, and incident communications through established channels

#### Interactions with Existing Roles
- Advises the Product Manager on security or compliance constraints that affect scope and acceptance criteria
- Partners with the Engineering / Technical Lead and Developers to select and implement appropriate controls
- Helps the Project Manager record risk owners, mitigations, dependencies, and escalation needs
- Coordinates with QA/Testing on security-related validation and with Support/Operations on incident readiness

### Support / Operations Representative

#### Role Summary
Represents the teams that operate and support the delivered service, ensuring operational needs and customer support handoffs are considered before and after release.

#### Responsibilities
- Identify monitoring, alerting, capacity, reliability, and support readiness needs
- Review runbooks, known issues, escalation paths, and customer-facing support information
- Participate in deployment planning, smoke testing, and post-deployment checks as appropriate
- Feed operational incidents and support trends back into the project backlog

#### Goals
- Make services supportable and observable after release
- Reduce avoidable incidents and improve recovery readiness
- Enable timely, consistent support for customers

#### Typical Communication
- Operational readiness and release reviews
- Runbooks, support notes, and known-issue updates
- Incident coordination and post-incident improvement discussions

#### Interactions with Existing Roles
- Works with the Project Manager to plan operational handoffs, release coordination, and escalation paths
- Partners with the Product Manager on customer impact, known issues, and support implications of scope decisions
- Coordinates with Developers and the Engineering / Technical Lead on monitoring, reliability, deployment, and incident fixes
- Works with QA/Release Manager on smoke tests and post-deployment verification, and with Security/Compliance on incident readiness where applicable

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
