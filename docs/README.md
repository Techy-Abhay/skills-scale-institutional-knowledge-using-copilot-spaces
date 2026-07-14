# OctoAcme Project Management Documentation

## About OctoAcme's Project Management Approach

OctoAcme follows a structured, customer-first approach to project management designed to deliver value iteratively while maintaining clear ownership and accountability. Our methodology emphasizes data-informed decisions, psychological safety, and continuous improvement across all project phases.

**Core Principles:**
- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager and Product Lead
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## Project Lifecycle Overview

OctoAcme projects flow through five key phases:

1. **Initiation** → Validate business needs, align stakeholders, confirm feasibility
2. **Planning** → Break work into shippable increments, define dependencies and timeline
3. **Execution** → Build, test, and deliver with embedded quality gates
4. **Release** → Deploy to production with standardized processes and verification
5. **Close & Retrospective** → Capture learnings and convert to actionable improvements

Each phase has dedicated documentation and checklists to ensure consistency and reduce risk.

## How OctoAcme Delivers

**Team Structure & Communication:**
- Projects are led by clear roles: Project Manager (coordination), Product Manager (outcomes), Developers (implementation), and QA (quality)
- Daily standups (15 min) focus on progress, blockers, and dependencies
- Weekly delivery syncs and stakeholder updates maintain transparency
- Clear escalation paths ensure blockers surface quickly

**Quality & Testing:**
- Unit tests, integration tests, and end-to-end smoke tests validate critical flows
- All PRs require passing CI/CD checks and at least one approval before merging
- Security scanning is embedded in the CI pipeline
- Manual QA validates feature acceptance when needed

**Tracking & Metrics:**
- GitHub Projects boards organize work through Backlog → Ready → In Progress → In Review → QA → Done
- Small PRs (≤400 lines) enable faster reviews and reduce risk
- Velocity and burndown metrics track progress toward milestones
- Risk registers capture and escalate issues systematically

## Process Documents by Phase

### Getting Started
- **[Project Management Overview](octoacme-project-management-overview.md)** — High-level introduction to OctoAcme's roles, artifacts, and lifecycle
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Define responsibilities for Project Managers, Product Managers, Developers, and QA

### By Project Phase

**Initiation Phase:**
- **[Project Initiation Guide](octoacme-project-initiation.md)** — Validate business need, align stakeholders, create a lightweight Project One-pager, decide go/no-go for planning

**Planning Phase:**
- **[Project Planning](octoacme-project-planning.md)** — Break work into shippable increments, prioritize backlog, estimate scope, identify dependencies and integration points, define release milestones

**Execution Phase:**
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage day-to-day execution, track progress, enforce quality standards, run standups and demos, escalate blockers

**Release Phase:**
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Standardize releases, conduct pre-release verification, deploy to production, prepare rollback plans, manage incidents

**Close & Retrospective Phase:**
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Conduct blameless retrospectives, capture learnings, convert action items into backlog work, measure improvement impact

### Cross-Cutting Concerns
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identify and manage risks, maintain risk registers, communicate with stakeholders, escalation paths, incident playbooks

## Quick Reference Guide

### New to OctoAcme?
1. Start with **[Project Management Overview](octoacme-project-management-overview.md)** for a high-level introduction
2. Review **[Roles & Personas](octoacme-roles-and-personas.md)** to understand your role and responsibilities
3. Follow the process documents that match your project phase

### Starting a New Project?
Follow this sequence:
1. **[Project Initiation Guide](octoacme-project-initiation.md)** — Validate the idea and get approval
2. **[Project Planning](octoacme-project-planning.md)** — Create your roadmap and backlog
3. **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage daily delivery

### During Execution?
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage sprint workflow and quality gates
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Surface and escalate blockers
- **[Project Planning](octoacme-project-planning.md)** — Reference your acceptance criteria and Definition of Done

### Preparing for Release?
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Conduct pre-release checks, deploy safely, manage rollbacks

### Project Complete?
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Run a blameless retro, capture learnings, create action items

## Key Artifacts & Templates

Across OctoAcme projects, you'll work with:
- **Project One-pager** (initiation) — Problem, goal, success metrics, stakeholders, timeline, risks, team
- **Prioritized Backlog** (planning) — Items with acceptance criteria, estimates, owners
- **Definition of Done** (planning) — Clear criteria for when work is complete
- **Risk Register** (ongoing) — ID, description, impact, likelihood, owner, mitigation
- **Release Notes** (release) — Summary of changes, migration steps, known issues
- **Retrospective Notes** (close) — Learnings, action items, owners, due dates

## Communication Cadence

- **Daily**: Team standups (15 min) — progress, blockers, dependencies
- **Weekly**: PM + Product Lead sync — alignment and decisions
- **Twice-weekly**: Delivery team standup (or as agreed)
- **Monthly**: Stakeholder updates — progress, risks, metrics
- **Ad-hoc**: Escalations for blockers, security incidents, critical issues

## Continuous Improvement

OctoAcme is committed to learning and iteration:
- After each sprint, release, or milestone, conduct a retrospective
- Convert action items into tracked backlog work
- Measure the impact of process improvements
- Celebrate wins and encourage psychological safety
- Keep this documentation current with team feedback

---

**Questions or feedback?** Create an issue using the [Process Doc Update template](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) to suggest improvements or additions to these docs.
