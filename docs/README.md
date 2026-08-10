# OctoAcme Project Management Process Documentation

Welcome to the OctoAcme project management docs. This folder is the central hub for our processes covering project initiation, planning, execution and tracking, release and deployment, risk management and communication, retrospectives, and role definitions. These guides are intended to help new team members, PMs, product managers, developers, QA, and stakeholders understand how we run projects and where to find templates, checklists, and decision gates.

OctoAcme follows a clear project lifecycle: Initiation (validate the problem and define success metrics with a Project One-pager), Planning (kickoff, prioritize backlog, estimate, define Definition of Done, and create a release/milestone plan), Execution (implement in small increments with a disciplined PR and CI workflow, track work on a project board), and Release & Close (deploy safely, verify, and conduct retrospectives to capture learnings). Key artifacts — Project One-pager, backlog items with acceptance criteria, Risk Register, release notes, and Definition of Done — keep work aligned and auditable.

Work is organized around small, iterative increments and explicit workflows: a project board with columns (Backlog → Ready → In Progress → In Review → QA → Done), a pull‑request process that favors small PRs (<= 400 lines), PR descriptions that link the issue and acceptance criteria, automated CI checks and linting, and at least one required approval before merging (per team policy). Planning expects backlog items to include acceptance criteria and estimates, and items pulled into a sprint must meet the Definition of Done.

Roles are explicit: Project Manager (coordinates delivery, schedules, risks, communications), Product Manager (defines outcomes, prioritizes backlog, measures success), Developers (implement and test), and QA/Testing (validate acceptance criteria). Communication cadence supports alignment and escalation: daily standups, weekly delivery syncs and PM–PdM alignment, demos at sprint/milestone ends, monthly stakeholder updates, and a clear escalation path (team → PM → Product Lead → Sponsor). Quality assurance is layered: unit and integration tests, CI security scanning, end‑to‑end smoke tests for critical flows, manual QA as needed, and pre‑release checklists that require passing CI and rollback plans. Retrospectives convert learnings into actionable backlog items for continuous improvement.

## Documentation index
- octoacme-project-management-overview.md
- octoacme-project-initiation.md
- octoacme-project-planning.md
- octoacme-execution-and-tracking.md
- octoacme-risks-and-communication.md
- octoacme-release-and-deployment.md
- octoacme-retrospective-and-continuous-improvement.md
- octoacme-roles-and-personas.md

## How to use these docs
1. New to OctoAcme? Start with the Project Management Overview and Roles & Personas.
2. Starting a new project? Follow: Initiation → Planning → Execution → Release → Retrospective.
3. Want to update or add content? Use the `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml` issue template to propose changes.
4. Templates and checklists are included in the referenced docs — copy them into your project repo as needed.

---
