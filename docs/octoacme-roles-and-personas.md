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

## Scrum Masters / Agile Delivery Leads

### Role Summary
Scrum Masters and Agile Delivery Leads facilitate team ceremonies, improve delivery flow, and help the team resolve process impediments.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and help remove delivery impediments
- Protect the team from unnecessary interruptions and unclear priorities
- Coach the team on iterative delivery, continuous improvement, and psychological safety
- Track process health and escalate persistent delivery constraints

### Goals
- Improve predictability and team flow
- Reduce avoidable blockers and handoff delays
- Build a sustainable, continuously improving delivery process

### Typical Communication
- Daily coordination with Developers and the Project Manager
- Regular planning and retrospective facilitation with the delivery team
- Escalation of cross-team or organizational impediments to the Project Manager

---

## UX/Design Leads

### Role Summary
UX/Design Leads shape the user experience, advocate for usability and accessibility, and ensure that design decisions are grounded in customer needs and research.

### Responsibilities
- Define interaction patterns, user flows, prototypes, and accessibility requirements
- Conduct or synthesize user research and usability feedback
- Communicate design rationale and incorporate review feedback
- Collaborate on acceptance criteria and usability validation
- Identify design risks and dependencies early

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Align implementation with validated customer needs
- Minimize rework caused by late usability or accessibility findings

### Typical Communication
- Partner with Product Managers to clarify outcomes and customer needs
- Work with Developers on feasible implementations and design reviews
- Coordinate with QA/Testing on accessibility and usability acceptance
- Share validated findings and design decisions with Stakeholders

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads / Engineering Leads provide technical direction and guardrails for implementation, architecture, quality, and delivery trade-offs.

### Responsibilities
- Guide system design, architecture, standards, and technical debt decisions
- Review major implementations and identify technical dependencies or risks
- Support Developers with estimates, design feedback, and complex problem-solving
- Coordinate technical decisions across teams and delivery streams
- Recommend sequencing that balances speed, maintainability, security, and reliability

### Goals
- Deliver maintainable and reliable solutions
- Make technical trade-offs visible and intentional
- Reduce integration risk and repeated design mistakes

### Typical Communication
- Collaborate with Developers on design reviews and implementation
- Coordinate technical dependencies, estimates, and risks with Project Managers
- Discuss feasibility and sequencing with Product Managers
- Partner with QA/Testing and Security Leads on testability and secure design

---

## QA Leads / Test Leads

### Role Summary
QA Leads / Test Leads define and coordinate the quality strategy, ensuring that acceptance criteria and release gates are testable and consistently validated.

### Responsibilities
- Define test scope, automation priorities, test data needs, and defect workflows
- Clarify acceptance criteria and quality risks with Product Managers
- Coordinate unit, integration, end-to-end, accessibility, and manual test coverage
- Track defects and participate in release readiness decisions
- Maintain quality metrics and promote testability practices

### Goals
- Detect defects early and reduce escaped defects
- Make release quality and residual risk visible
- Establish repeatable, automated validation for critical flows

### Typical Communication
- Work with Developers on testability, automation, and defect resolution
- Partner with Product Managers and UX/Design Leads on acceptance criteria
- Provide quality risks and readiness updates to Project Managers
- Coordinate release verification with Release Managers and security expectations with Security Leads

---

## Release Managers / Deployment Leads

### Role Summary
Release Managers / Deployment Leads coordinate deployment readiness, release execution, rollback planning, and post-release verification.

### Responsibilities
- Maintain release plans, deployment windows, and release communication
- Verify that pre-release requirements and rollback plans are complete
- Coordinate staging deployment, smoke testing, production release, and verification
- Facilitate release decisions and incident escalation when deployment risk changes
- Capture release outcomes and follow-up improvements

### Goals
- Deliver releases safely and predictably
- Reduce deployment disruption and recovery time
- Ensure stakeholders and support teams are prepared

### Typical Communication
- Coordinate release readiness with Technical, QA, Security, and UX/Design Leads
- Provide schedules and risk updates to Project Managers and Stakeholders
- Notify Customer/Support Representatives and support teams about impact and known issues
- Escalate failed or high-impact deployments through the incident process

---

## Security Leads

### Role Summary
Security Leads provide security requirements and expertise, oversee vulnerability management, and help teams respond appropriately to security risks.

### Responsibilities
- Define security requirements and threat-model important changes
- Review vulnerabilities, mitigations, and residual risk
- Coordinate security testing and incident response requirements
- Guide secure coding and dependency-management practices
- Escalate security incidents and release blockers according to policy

### Goals
- Prevent avoidable security risks
- Make security trade-offs and residual risk explicit
- Ensure timely and effective incident response

### Typical Communication
- Partner with Technical Leads and Developers on secure implementation
- Coordinate with QA Leads on security test coverage
- Advise Release Managers on release gates and rollback or mitigation plans
- Report security risks and escalation needs to Project Managers and Stakeholders

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives represent customer experience and frontline support knowledge across planning, validation, release, and post-release improvement.

### Responsibilities
- Communicate customer impact, recurring issues, and support trends
- Provide feedback on likely release impacts and support readiness
- Help validate that documentation, workflows, and known-issue guidance meet customer needs
- Coordinate escalations and expected support coverage
- Feed customer findings back into backlog prioritization and retrospectives

### Goals
- Reduce customer friction and avoidable support demand
- Improve release readiness from a customer and support perspective
- Keep product priorities informed by recurring customer evidence

### Typical Communication
- Share customer insights and prioritization evidence with Product Managers
- Provide release impact and support considerations to Project Managers and Stakeholders
- Coordinate validation and known-issue guidance with QA/Testing and UX/Design Leads
- Work with Release Managers on customer communications and post-release monitoring

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

