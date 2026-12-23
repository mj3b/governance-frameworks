# CDCF Project Lifecycle

This document describes the stages through which a technology project passes within the Catholic Digital Commons Foundation (CDCF). The process is designed to ensure mission
alignment, technical excellence, and sustainable governance.

---

## How the CDCF supports projects

The CDCF is a builder commons, not only a reviewer. Its manifesto describes its mission as to "aggregate, vet, and communalize" tools built across the Church, by providing
"institutional credibility, rigorous peer review, and shared documentation" so that "local ingenuity becomes a global resource." The gates below record what a project has
reached; at every stage the CDCF also works with the project to help it reach the next one.

- **Before a proposal.** Project teams can talk with the CDCF before proposing, to understand the criteria and shape a proposal that can meet them.
- **At each gate.** A review explains which criteria are met and what remains, so that a project knows what to work on rather than only whether it passed. Where a criterion is
  not yet met, the aim is a concrete plan to meet it.
- **During incubation.** Mentors, peer review from the CDCF's technical, theological, and canonical expertise, and shared templates and documentation help the project meet the
  remaining criteria. Lessons from one project are written up so that the next one does not start from scratch.
- **Toward graduation and beyond.** Much of the work of graduation is generalizing a tool built for one parish, diocese, or institution so that others can adopt it: documentation
  for independent deployment, configuration for local needs, conformance to shared standards. When a project is built around sensitive data from a local institution, the
  generalized project must not contain such sensitive data; in the case of training AI models on an institution's data, refer to the research memo [Synthetic Data for AI
  Development](../research/trusted-data-infrastructure-catholic-ministry.md#synthetic-data-for-ai-development).

The commons works in both directions. Institutions draw on shared tools and standards, and they also contribute back: their own tools proposed as projects, local adaptations
(such as proper calendars or local schemas), improvements, and the experience of deploying CDCF projects in practice, including incidents and near misses. A tool that serves one
diocese well can, through the commons, serve many.

---

## 1. Proposal Phase

Any community member or institution can propose a project for CDCF consideration, including a tool it has already built for its own needs.

- **Submission:** A project proposal is submitted via a formal request, including a clear statement of purpose and its potential service to the Church.
- **Initial Review:** The [Technical Advisory Council](./committees.md) (TAC) performs an initial screening for mission alignment and canonical scope.

## 2. Incubation (Gate 1)

A project accepted into incubation becomes an official CDCF candidate.

- **Entrance Criteria:** Satisfies Criterion 1 (Mission Alignment) and demonstrates a plan for satisfying Criteria 2-6.
- **Objective:** Build toward Graduation by satisfying all Gate 1 and Gate 2 criteria.
- **Mentorship:** Incubating projects may be assigned mentors to guide them through the CDCF's governance and technical standards.

## 3. Graduation (Gate 2)

A project graduates to active CDCF status when it has demonstrated operational readiness and long-term sustainability.

- **Entrance Criteria:** Satisfies all 8 CDCF Project Vetting Criteria.
- **Status:** Recognised as a mature, "active" CDCF project. It is considered ready for wide-scale deployment across Catholic institutions.

## 4. Active Status

Active projects are the core of the CDCF ecosystem.

- **Ongoing Requirements:** Must maintain satisfaction of all criteria, including regular security audits, community governance, and adherence to updated standards.
- **Governance:** Managed by a Project Management Committee (PMC) or equivalent accountable body.

## 5. Retirement (The Attic)

A project that is no longer actively maintained or that has been superseded by other technology may be moved to the Attic.

- **Process:** Initiated by the PMC or the CDCF board when a project is no longer viable or aligned with current needs.
- **Status:** The project remains available for historical reference but is no longer officially supported or endorsed for new deployments.

---

## Data repositories and technical standards

This lifecycle applies to projects. CDCF data repositories and technical standards follow a separate process, curated by the
[Catholic Engineering Task Force](../standards/committees.md) (CETF). Software that implements or serves them is a project and follows this lifecycle.
