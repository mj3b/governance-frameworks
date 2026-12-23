# The Catholic Engineering Task Force (CETF)

## Purpose

The **Catholic Engineering Task Force (CETF)** is the CDCF body that curates the Foundation's **data repositories** and **technical standards**: the registries of identifiers and
reference data for the realities of Catholic life (liturgical celebrations, ecclesiastical circumscriptions, Magisterial documents, and others), and the specifications that
define them, such as identifier schemes and data schemas. Each data repository or standard is developed by a **working group** of the CETF, composed of members with the domain
expertise necessary to ensure that it faithfully and accurately represents the Catholic realities it encodes.

The CETF and its working groups operate under the authority of the CDCF. The data they curate (liturgical, canonical, scriptural, theological, and historical) falls under the
jurisdiction of the competent Church authority, and with respect to that data they operate in filial submission to it. Their work is a service to the Church, not an independent
exercise of authority.

### A separate track from project review

Data repositories and technical standards are not Foundation Projects. They do not pass through the [project lifecycle](../project-governance/lifecycle.md) or the Gate 1 and
Gate 2 [vetting criteria](../project-governance/project-vetting-criteria.md), and the bodies that review projects do not review them. They are governed by the CETF through the
process described below. The Ecclesial Advisory Council may still give non-binding guidance on them, as on any initiative of the Foundation (bylaws Art. VI §3), but its review
is not a required step.

Software that implements or serves a data repository or standard, such as an API, a library, or an application, is a project, and follows the project lifecycle like any other.

### How the CETF is formed

The CETF is formed through the CDCF's academic partnerships. Its members are drawn chiefly from Catholic universities and ecclesiastical faculties (bylaws Art. I §2, purpose 3) and
from Catholic associations and learned societies (purpose 4), together with participants from Church institutions and practitioners, as described under
[Composition](#composition).

The CETF is a body of its own, distinct from the Technical Advisory Council, and reports directly to the Board. It recruits members through the Foundation's academic
partnerships, with the help of the Academic and Scholarly Collaboration Committee (bylaws Art. V §1) if the Board establishes one.

Once the Board has expressly authorized it (bylaws Art. V §2), the CETF may approve releases. Until then, its approvals are recommendations to the Board.

> **Current status:** the CETF's working groups have not yet been formally constituted.

---

## Composition

Each CETF working group must include representation from the following categories, as appropriate to the domain of its data repository or standard:

### 1. Members of the Church hierarchy and hierarchical institutions

Standards that represent ecclesial realities — diocesan structures, liturgical rites, magisterial documents — must be developed with the direct participation of the Church
institutions that are authoritative for those realities. This may include:

- Representatives of diocesan curias or episcopal conferences
- Officials of dicasteries of the Roman Curia (where the standard touches on matters under their competence)
- Superiors or delegates of religious institutes (where relevant)

Their participation ensures that standards reflect the Church's own understanding of its structures and are received with ecclesial legitimacy.

### 2. Academic experts

The rigour and accuracy of CDCF standards requires the contribution of scholars with deep expertise in the relevant domain. Depending on the standard, this may include experts in:

- **Theology** and **dogmatic tradition**
- **Sacred Scripture** and biblical studies
- **Ecclesiology** and **Canon Law**
- **Liturgy** and sacramental theology
- **Moral theology** and social doctrine
- **Philosophy**
- **Church history** and hagiography

Catholic universities and ecclesiastical faculties are natural homes for this expertise and are encouraged to participate through their theology, philosophy, and canon law
faculties (bylaws Art. I §2, purpose 3). Catholic associations and learned societies in these disciplines are also invited to propose members, bringing together scholars, teachers,
pastors, clergy, religious, and lay professionals (purpose 4).

### 3. Catholic universities with computer science departments

Standards must be technically sound and implementable. Catholic universities with computer science or information science departments bring the capacity to:

- Evaluate data modelling choices and identifier schemes
- Assess interoperability with existing systems and standards (e.g., Unicode, BCP 47, ISO standards)
- Conduct formal reviews of proposed specifications
- Contribute research on best practices in data standardisation

The involvement of Catholic universities bridges the gap between ecclesial knowledge and technical implementation, and provides a formation opportunity for students in the service
of the Church.

### 4. Practitioners and industry participants

Those who have been building Catholic software in practice bring irreplaceable real-world knowledge. This includes:

- Software companies that work for bishops' conferences, dioceses, and Church institutions
- Independent developers who maintain widely used Catholic software (liturgical calendars, parish management tools, catechetical apps, etc.)
- Technology teams within Catholic healthcare systems, educational networks, and charitable organisations

Practitioners ensure that standards are grounded in the realities of implementation, adoption, and deployment — not only in theory.

---

## Formation of a working group

A new working group is formed when the CETF identifies or receives a proposal for a new data repository or area of standardisation. The process is as follows:

1. **Proposal.** A proposal is submitted to the CETF, identifying the domain, the need for a shared data repository or standard, and the anticipated scope.
2. **Review.** The CETF reviews the proposal for alignment with the Foundation's mission and for feasibility.
3. **Call for participation.** Upon acceptance, the CETF issues a call for participation, inviting members from each of the four composition categories described above, in
   particular through the CDCF's academic partners and learned societies.
4. **Constitution.** The working group is formally constituted with a named chair and an initial membership roster. The chair is responsible for facilitating the working group's
   work and reporting to the CETF.
5. **Charter.** The working group drafts a charter defining the scope of the data repository or standard, the intended deliverables, the review process, and the timeline.

---

## Working process

CETF working groups follow an open, iterative process:

- **Drafting.** The working group produces an initial draft of the data repository or standard, drawing on existing scholarship, data sources, and practical implementations.
- **Community review.** Drafts are published for public review. Feedback is solicited from the broader Catholic developer community, ecclesial institutions, and academic experts.
- **Revision.** The working group revises the draft in response to feedback, documenting substantive changes and the rationale for decisions.
- **Quality assurance.** Before a release is submitted for approval, it is checked by at least one person who had no role in preparing it. That person may be a member of another
  working group, or a member of the same working group with no role in that release. QA checks that the data is complete and consistent, that identifiers are unique and stable,
  that sources are cited, and that the release conforms to its schema. The result is recorded with the release, and any problems found are resolved before approval.
- **Theological review.** A record that assesses doctrinal authority is released only after explicit theological review by a named reviewer, recorded in the record, which also
  states whether AI tools drafted or extracted it.
- **Approval.** The final draft is submitted to the CETF for approval. For data repositories and standards touching on matters of doctrine, liturgy, or canonical structure, the
  competent ecclesial authority is consulted before final approval. Until a release is approved, its identifiers are drafts.
- **Publication.** Approved releases are published in the CDCF's repositories and are versioned for ongoing maintenance.

---

## Governance principles

- **Ecclesial fidelity.** Standards must faithfully represent the Church's own understanding of the realities they encode. Where the Church has defined structures, rites, or
  teachings, the standard must conform to those definitions.
- **Subsidiarity.** Standards should define the minimum necessary for interoperability, leaving room for local adaptation where appropriate.
- **Openness.** The standards development process is open to participation from the entire Catholic community. Drafts, deliberations, and decisions are documented publicly.
- **Technical excellence.** Standards must be technically rigorous, well-documented, and implementable by developers of varying skill levels.
- **Stability and versioning.** Published standards are versioned. Breaking changes require a new major version and a clear migration path.
