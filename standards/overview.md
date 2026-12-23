# CDCF Standards: Overview

## Why standards matter

Catholic institutions worldwide develop software to serve the Church's mission — liturgical calendars, parish management systems, catechetical platforms, sacramental record-keeping
tools, and much more. In the absence of shared standards, these projects operate in isolation: they define their own identifiers, structure their own data models, and make their
own assumptions about how to represent the realities of Catholic life in code.

The result is fragmentation. A liturgical calendar app cannot exchange data with a parish management system. A diocesan database uses one set of identifiers for its parishes while
a national directory uses another. The Roman Missal editions are referenced differently across every project that needs them.

**Standards solve this.** By establishing shared, canonical identifiers and data representations for the entities and realities of Catholic life, the CDCF enables:

- **Interoperability.** Catholic software projects can exchange data and work together, regardless of who built them or where they are deployed.
- **Quality assurance.** Adherence to CDCF standards signals that a project is rooted in Catholic tradition and has engaged seriously with the ecclesial realities it represents.
- **Reduced duplication.** Developers can build on a shared foundation rather than reinventing the same data models in isolation.
- **Ecclesial accuracy.** Standards developed with the participation of theologians, liturgists, canonists, and Church institutions ensure that software faithfully represents the
  Church's own understanding of its structures, rites, and traditions.

---

## Standards as ecclesial and academic collaboration

Standards are where the CDCF's work on ecclesiastical data happens. The bylaws charge the Foundation to collaborate with the Holy See, Vatican Dicasteries, Bishops' Conferences,
dioceses, and other ecclesial institutions in the organization, structuring, preservation, and ethical use of ecclesiastical data, "including liturgical, scriptural, canonical,
theological, and historical resources" (Art. I §2, purpose 2). Each of the proposed and anticipated standards below encodes one of these kinds of resource:

| Kind of ecclesiastical data | Proposed or anticipated standards                                                    |
| :-------------------------- | :----------------------------------------------------------------------------------- |
| Liturgical                  | Liturgical events (CLEDR), Roman Missal editions (CRMETDR), liturgical texts         |
| Scriptural                  | Catholic Bible editions                                                              |
| Canonical                   | Dioceses and eparchies, parishes, religious institutes, and other canonical entities |
| Theological                 | Magisterial documents (CMDDR)                                                        |
| Historical                  | Roman Pontiffs, Roman Martyrology entries                                            |

The CDCF does not define these realities; the Church does. A standard is therefore developed _with_ the institutions that are authoritative for its domain, not on their behalf. Its
scholarly rigour comes from the two other partners the bylaws name: Catholic universities and ecclesiastical faculties (purpose 3), and Catholic associations and learned societies
(purpose 4). The [Catholic Engineering Task Force](./committees.md) (CETF), formed through those academic partnerships, brings all three together with the practitioners who
implement the standards.

---

## Proposed standards

The CDCF has begun proposing standards in areas where the need for interoperability is most immediate. The following are **initial proposals** — preliminary work intended to seed
the conversation and provide a starting point. Each proposal is reviewed and refined by a working group of the [Catholic Engineering Task Force](./committees.md) (CETF). Once the
Board has expressly authorized it (bylaws Art. V §2), the CETF may approve releases. Until then, its approvals are recommendations to the Board. Data repositories and standards
follow this CETF process, not the project lifecycle and vetting criteria.

| Standard                                                        | Repository                                                  | Status   | Description                                                                                                                                                                                                                                     |
| :-------------------------------------------------------------- | :---------------------------------------------------------- | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CMDDR** — Common Magisterial Document Data Repository         | [CatholicOS/cmddr](https://github.com/CatholicOS/cmddr)     | Proposed | Canonical identifiers and classification for Magisterial documents of the Catholic Church (encyclicals, apostolic constitutions, motu proprii, etc.), including document type taxonomy, issuer identification, and magisterial authority level. |
| **CRMETDR** — Common Roman Missal Editio Typica Data Repository | [CatholicOS/crmetdr](https://github.com/CatholicOS/crmetdr) | Proposed | Canonical identifiers for every published edition of the Latin Roman Missal, from the first _Missale Romanum_ of 1474 through the 2008 reimpressio emendata, including a scheme for identifying vernacular translations.                        |
| **CLEDR** — Common Liturgical Events Data Repository            | [CatholicOS/cledr](https://github.com/CatholicOS/cledr)     | Proposed | Canonical identifiers for liturgical celebrations (solemnities, feasts, memorials, etc.) in the Temporale and Sanctorale cycles, with cross-mappings to existing implementations (LitCal API, RomCal, ePrex).                                   |

> **Note:** These repositories represent proposed work, not completed standards. No CETF working group has yet been formally constituted for any of them, and their identifiers
> remain drafts until a release is approved. The repositories serve as a starting point for discussion and as an invitation for the Catholic community to participate in their
> development through the CETF.

---

## Future standards

The scope of standardisation needed is vast. The following are areas where the CDCF anticipates standards will be necessary, though work has not yet formally begun:

- **Dioceses and eparchies.** Standardised identifiers for all Catholic dioceses, eparchies, archdioceses, and other particular churches worldwide, including historical entities
  that have been merged, suppressed, or renamed.
- **Roman Martyrology entries.** Standardised identifiers for the entries of the _Martyrologium Romanum_, enabling interoperability among liturgical software, hagiographic
  databases, and catechetical platforms.
- **Roman Pontiffs.** Standardised identifiers for all Bishops of Rome, supporting historical research, document attribution, and liturgical references.
- **Catholic Bible editions.** Standardised identifiers for all Catholic editions of Sacred Scripture that have been published throughout history, including the _Vulgate_, the
  _Nova Vulgata_, and the many approved vernacular translations.
- **Liturgical texts and translations.** Standardised representations of approved liturgical texts across languages and rites.
- **Canonical structures.** Standardised identifiers for parishes, religious institutes, ecclesial movements, and other canonical entities.

Each of these areas will require its own CETF working group with appropriate domain expertise. The list above is illustrative, not exhaustive — the Catholic community is invited
to propose additional areas where standardisation would serve the common good.

---

## Relationship to CDCF project governance

CDCF standards and CDCF projects are distinct but complementary:

- **Standards** define shared data models, identifiers, and representations. They are reference specifications, not software.
- **Projects** are software implementations that may adopt and implement CDCF standards.

A project's adherence to relevant CDCF standards may be considered as part of the [vetting criteria](../project-governance/project-vetting-criteria.md) for Foundation Project
status, particularly under Criterion 3 (Transparency of Scope and Operation) and Criterion 8 (Governance, Maintenance, and Subsidiarity Compatibility).

---

## Status of CDCF standards

CDCF standards are voluntary reference standards. Institutions and projects adopt them because shared representations make their work interoperable, not because the CDCF can
require it: the Foundation is a civil nonprofit and holds no canonical authority. Its Ecclesial Advisory Council gives non-binding guidance, and final ecclesial authority remains
with the Church (bylaws Art. VI).

"Canonical" in a _canonical identifier_ carries its data and software sense: the reference form of an identifier that other representations map to. It is not a claim of canon-law
status. Where a standard represents realities that canon law or the liturgical books govern, such as dioceses or liturgical celebrations, it follows the Church's determinations and
does not make them; for standards touching on doctrine, liturgy, or canonical structure, the appropriate ecclesial authority is consulted before final approval, as described in the
[CETF working process](./committees.md#working-process).

Each data repository should state this sense in its README and in its registry metadata, so that it travels with the data.
