# Trusted Data Infrastructure for Catholic Ministry

|                   |                                                                                                                                  |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| **Document type** | Research memo                                                                                                                    |
| **Authors**       | Mark Julius Banasihan, Member, Technical Advisory Council. Sections on ecclesial data and the data tiers by Fr. John R. D'Orazio |
| **First version** | March 7, 2026, for U.S.A. C-DART 1 discussion. Broadened beyond AI in April 2026                                                 |
| **This revision** | December 23, 2026. Synthetic data sections rewritten; ecclesial data sections carried over, with Tier 1 updated to match         |
| **Status**        | Working draft. The authors' research; it records no decision of the Technical Advisory Council                                   |
| **Relationship**  | Supplementary research underlying [CDCF Project Vetting Criteria v0.2](../project-governance/project-vetting-criteria.md)        |

---

## Table of Contents

1. [The Core Argument](#the-core-argument)
2. [The Catholic Data Stewardship Challenge](#the-catholic-data-stewardship-challenge)
3. [Institutional Data: Scale and Sensitivity](#institutional-data-scale-and-sensitivity)
4. [Ecclesial Data: The Shared Patrimony of the Church](#ecclesial-data-the-shared-patrimony-of-the-church)
5. [Synthetic Data for AI Development](#synthetic-data-for-ai-development)
6. [What the Church Asks First](#what-the-church-asks-first)
7. [What Catholic Institutions Could Build](#what-catholic-institutions-could-build)
8. [Three Tiers of Catholic Data](#three-tiers-of-catholic-data)
9. [The CDCF Role Across Data Tiers](#the-cdcf-role-across-data-tiers)
10. [Relationship to the CDCF](#relationship-to-the-cdcf)
11. [Limits of This Review](#limits-of-this-review)
12. [Corrections to the March 2026 Version](#corrections-to-the-march-2026-version)
13. [Appendix: The Test in Python](#appendix-the-test-in-python)
14. [Bibliography](#bibliography)

---

## The Core Argument

Catholic institutions look after two kinds of data. They differ in character, and each needs its own kind of shared infrastructure.

**Institutional data** (patient records, student files, case management data, parish engagement) is personal and sensitive. A synthetic file made from it can still reveal
someone in the
original, and it is least accurate about the rare and overlapping cases that Catholic ministry most wants to understand.

**Ecclesial data** — the Liturgy, Sacred Scripture, Magisterial documents, canonical structures — belongs to the universal Church. It is not private data but shared patrimony,
and its challenge is not privacy but standardization. Dozens of independent projects digitize these realities with incompatible identifiers, data models, and classification
schemes, producing fragmentation where the Church's own unity demands coherence.

Both data domains require trusted infrastructure: governance frameworks, validation standards, and interoperability protocols that allow Catholic institutions to steward their data
responsibly, exchange it where appropriate, and build technology that serves their missions.

The March 2026 version of this memo said synthetic data resolves the tension between using sensitive records and protecting the people in them. The evidence supports something
smaller. Synthetic files are useful for testing software, training staff and trying out an analysis. When a result will affect a person, the work needs real records under real
safeguards. This memo gives a way to tell those situations apart and a one-page statement to ask for before accepting a synthetic file. It then sets out how the data that
belongs to the whole Church can become a genuine commons.

---

## The Catholic Data Stewardship Challenge

On one side, Catholic institutions hold sensitive data about the same families in legally separate places. A family that receives care at a Catholic hospital, educates their
children at a Catholic school, receives services from Catholic Charities, and participates in parish life appears in four separate Catholic data systems.

On the other side, they collectively steward the digital representations of realities that belong to the universal Church — the Roman Calendar, the editions of Sacred Scripture,
the documents of the Magisterium, the organizational structure of dioceses and parishes — but with no shared standards for how those realities are identified and represented in
code. Every liturgical software project, every Bible application, every diocesan database has had to invent its own data model for the same shared patrimony.

The first challenge requires privacy-preserving infrastructure. The second requires standardization infrastructure. Both require the same institutional response: shared governance
frameworks developed collaboratively by Church institutions with the assistance of specialized technologists.

---

## Institutional Data: Scale and Sensitivity

The scale is large. The Catholic Health Association counts 647 Catholic hospitals, with nearly 4.5 million admissions and nearly 19 million emergency visits in a year.[^1]
There are 5,829 Catholic schools with 1,674,907 students,[^2] and 169 Catholic Charities agencies serving more than 16 million people.[^3]

The March version called this data inaccessible for AI work and said that sharing agreements rarely scale. Catholic health care shows otherwise. Four Catholic systems (Bon
Secours Mercy Health, CommonSpirit, Providence and Trinity Health) were among the 30 members of Truveta in 2024. Truveta is a for-profit company that had gathered more than 100
million de-identified patient records and sells researchers access to them.[^4] SSM Health announced in 2021 that it would share de-identified records from 5 million patients
with Saint Louis University researchers.[^5]

So the choice is wider than synthetic data or nothing. De-identified records, shared counts, and analysis run inside the holder's own system are all established routes, and
each raises the questions of purpose, permission and benefit discussed below.

### Which Rules Apply

| Holder                             | Rule                                                                                                                                                                                                                                                                                                                                                    | What it means for a synthetic copy                                                                                                                                                 |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hospital or clinic**             | HIPAA lets a covered entity use patient information to create de-identified data.[^6] The result must meet one of two methods: removal of 18 listed identifiers with no known way left to identify the person, or an expert's documented finding that the risk of identification is very small.[^7]                                                     | The standard never mentions synthetic data. A file learned from patient records has to meet it like any other                                                                      |
| **Elementary or secondary school** | FERPA applies to schools that receive U.S. Department of Education funds. The Department says private and parochial schools at this level generally receive none and are generally outside it.[^8]                                                                                                                                                      | The March version called these records FERPA-protected. Many Catholic schools rely on state law, contracts and their own policies, and should check before promising families more |
| **Social service agency**          | Rules follow the program and the funder. Grantees under the Violence Against Women Act, for example, may not disclose individual information collected through their services, "regardless of whether the information has been encoded, encrypted, hashed, or otherwise protected," outside narrow exceptions such as the client's written consent.[^9] | Ask counsel before such records are used to train anything                                                                                                                         |
| **Parish**                         | The pastor is to keep the parish registers out of the hands of outsiders (can. 535 §4; CCEO can. 296 §4).[^10]                                                                                                                                                                                                                                          | See the next section                                                                                                                                                               |

**Research review still applies.** The March version said synthetic data would avoid delay at institutional review boards. Under the federal research rule, using identifiable
private information about living people for research involves human subjects.[^11] Training a generator on patient files for a research project is that kind of use, so the
board should hear about it before the training starts.

**Helping one person takes the real record.** On November 19, 2026, the Department of Health and Human Services published changes to the HIPAA Privacy Rule. They take effect on
January 19, 2027, with compliance due by July 19, 2027. A new provision permits a covered entity to share a person's health information with a social services agency or
community-based organization to coordinate that person's care.[^12] State law can be stricter. For a hospital that wants Catholic Charities to help a patient find housing, this
is the relevant door. A synthetic file has no patient in it to help.

---

## Ecclesial Data: The Shared Patrimony of the Church

A distinct category of data stewardship concerns the digital representation of realities that belong to the universal Church and are not private data but shared patrimony.

| Domain                    | What Must Be Represented                                                                        | Current State                                                                       |
| :------------------------ | :---------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Liturgy**               | The General Roman Calendar, proper calendars, feast rankings, seasonal cycles                   | Multiple independent implementations with incompatible identifiers                  |
| **Sacred Scripture**      | Approved editions and translations from the Vulgate through modern vernaculars                  | No shared registry of editions; every application invents its own references        |
| **Magisterial Documents** | Encyclicals, apostolic constitutions, conciliar decrees, dicastery instructions                 | No standard identifier scheme for type, issuer, or authority level                  |
| **Canonical Structures**  | Dioceses, eparchies, parishes, religious institutes, including historical entities              | Directories exist, but each uses its own numbering; no common identifiers link them |
| **Sacramental Records**   | Baptism, confirmation, marriage, ordination records maintained across diocesan register systems | Diocesan databases are mutually incompatible; no data exchange standard             |

This data does not face privacy constraints — the General Roman Calendar is public, the texts of Sacred Scripture are published, the documents of the Magisterium are freely
available. What it faces is a standardization deficit. The Church's own understanding of its structures, rites, and traditions has no authoritative digital expression that software
projects can build on. Every project that needs to reference a liturgical celebration, a Bible edition, or a Magisterial document must create its own classification from scratch.

The consequence is the fragmentation documented in the companion memo on [Catholic digital governance at scale](./fragmented-catholic-digital-governance.md): dozens of independent
projects digitizing the same shared realities in ways that cannot interoperate, cannot be jointly validated, and cannot serve the universal Church's need for coherent digital
infrastructure.

Trusted data infrastructure for ecclesial data means shared reference standards — developed by ecclesial authorities, academic experts, and specialized technologists working
together — that give the Church's shared patrimony a single, authoritative digital representation.

---

## Synthetic Data for AI Development

This section applies to institutional data only.

### Three Things Called Synthetic

The word covers files with very different origins, and the origin decides what a file can promise.

| Kind                                  | Made from                                                 | What it can promise                                                        | Suited to                                                    |
| :------------------------------------ | :-------------------------------------------------------- | :------------------------------------------------------------------------- | :----------------------------------------------------------- |
| **Simulated**                         | Published statistics, disease models, clinical guidelines | No private record goes in, so none can come out                            | Testing software, training, demonstrations                   |
| **Learned**                           | A file of real people's records                           | A lower risk, which has to be measured                                     | Trying out an analysis before asking for the real file       |
| **Learned with differential privacy** | The same file, with calculated noise added                | A mathematical limit on how much one person's record can change the result | Release outside the institution, if enough accuracy survives |

Synthea, an open-source patient simulator, belongs to the first kind. It accepts only public information and health statistics as inputs. Its authors recommend it for software,
teaching and other nonclinical work, and send clinical discovery back to real records.[^13]

The March version said that no real person's record is used to generate a synthetic one. That holds for the first row alone. In the other two, a model studies real records and
then writes new ones, so everyone in the original file has been used, whether or not anyone can be found in the copy.

### What the Privacy Evidence Shows

The National Institute of Standards and Technology (NIST) took up this question in its March 2025 guide to differential privacy. Synthetic data made without that method "may be
susceptible to privacy attacks," the guide warns, and it advises using the method wherever strong protection is needed (p. 47).[^14] The research explains the warning, and some
of it points the other way.

**Unusual people stand out.** A 2022 study tested a range of generators and found that the synthetic files either failed to stop inference attacks or lost their usefulness.
Which of the two would happen was hard to predict.[^15]

**The common safety test misses the problem.** Vendors and researchers often check how close each synthetic record sits to a real one. One team, with nothing but a generator's
outputs and the scores from such checks, recovered 78 to 100 percent of the outliers in the training data.[^16] A second team found that files judged private by these measures
were still highly vulnerable to an attacker asking whether a given person was in the original.[^17] A 2025 expert consensus study concluded that similarity measures should be
avoided. It asked for tests of two specific harms: learning that someone was in the data, and learning something new about them.[^18]

**Synthesis can still lower risk a good deal.** A 2020 study of two health datasets put the risk of identifying a person and learning something new at 0.0198 and 0.0086, below
a commonly used threshold of 0.09 and a fraction of the risk in the original files. Its authors worked with a company that develops synthesis software, a tie the paper
discloses.[^19] The studies differ in the generator, the data and the attack they test. The practical lesson is that a privacy claim belongs to one file and has to be shown for
that file.

In a Catholic setting an outlier is a person with a story: the one Tagalog-speaking family in a rural school, the patient with a rare diagnosis, the client whose combination of
needs nobody else has.

**Adoption is weaker evidence than it looks.** The March version pointed to two signals. NVIDIA was reported to have bought the synthetic data company Gretel for more than its
last valuation of $320 million, with terms undisclosed.[^20] That shows commercial interest. The Veterans Health Administration did begin generating synthetic data with the
vendor MDClone.[^21] In May 2022, though, the Department of Veterans Affairs wrote that it had a platform and "no policies in place regarding the use of that data."[^22]
Neither example settles whether a synthetic file is safe to share.

### What Gets Lost First

The closest precedent for the March proposal is public. Allegheny County, Pennsylvania, joins records from child welfare, behavioral health, aging, homelessness and other
programs, and its human services department serves one in five residents a year. In 2023 the Urban Institute and the county published a fully synthetic version of the 2021 file
and reported how well it worked.[^23]

For pairs of services that at least 0.5 percent of people received, the median gap between the synthetic and real counts was 5.2 percent. For rarer pairs it was 34.4 percent
(p. 21). To protect people, the team also left out geography, sexual orientation and veteran status. It described its privacy checks and withheld their results from the public
(pp. 27–28).

Health data shows the same pattern. A study of 1.85 million COVID-19 tests found that a synthetic copy tracked the national picture closely. Labels were suppressed for ZIP
codes with few tests, which cut the number of distinct ZIP codes by 66 percent, and usefulness fell notably in small samples.[^24] Adding differential privacy can sharpen the
effect. In one evaluation it changed the size of minority groups in the output, and the loss of accuracy fell more heavily on underrepresented people.[^25]

One early study reached a more hopeful conclusion. It compared analyses of real and synthetic patient data and called them similar because the differences were not
statistically significant (P > 0.05). Two of its authors worked for the vendor.[^26] A large P value means a difference went undetected. It does not show that two files agree.
The useful question is how large the gaps are, and for whom.

Pope Leo XIV names the preferential option for the poor among the standards for judging AI (n. 14).[^27] It applies here with some care, since a small group is not always a
poor one. Still, when a family's needs fall into a rare combination, that family is the one a synthetic file is most likely to get wrong. An average accuracy score can hide it.

### The Overlap Problem

The March version rested on two ideas. Catholic institutions see the same families in hospitals, schools, Catholic Charities agencies and parishes, which it called a view no
secular institution has. Each institution would then generate its own synthetic file and share only that.

Allegheny County answers the first claim, since a secular agency already joins several of these domains. The second idea undoes the first. When a hospital and a school each
make their own synthetic file, a synthetic family in one has no counterpart in the other. Learning how many families use both means joining the real records first, which is the
step the design was meant to avoid.

A small test shows both problems. Its code is in the [appendix](#appendix-the-test-in-python). It uses 10,000 invented people and four invented institutions.

**Separate files.** In the invented population, 174 people used all four institutions. The four separate totals (3,310, 1,588, 840 and 2,888) are consistent with any answer
from 0 to 840. Treating the four as unrelated gives 13.

**One joined file.** The second test joined the records and then ran three simple generators on them.

| Generator                                   | Typical error, common combinations | Typical error, rare combinations | Attacker guesses right |
| :------------------------------------------ | :--------------------------------: | :------------------------------: | :--------------------: |
| Redraws records it has seen                 |                 6%                 |               26%                |          80%           |
| Learns each field from the two before it    |                 6%                 |               43%                |          51%           |
| Adds noise for differential privacy (ε = 1) |                 5%                 |               33%                |          64%           |

"Rare" means shared by fewer than 0.5 percent of people, the same cut the county report used. The attacker looks for one person whose combination of traits is unique and
guesses whether that person was in the file. A coin flip scores 50 percent. Each score comes from 400 trials and could move about five points either way. Four more runs with
new invented populations kept the same order in the last two columns.

The first generator is the most faithful to rare cases and gives people away. The second resists this attack and loses the rare cases. The third sits between them. A real
product will do better or worse than these, and a stronger attack would find more. The trade-off itself is what a buyer should expect to see measured.

### Choosing by Purpose

_Antiqua et Nova_ asks that each application of AI be judged in its own context, by whether it promotes human dignity and the common good (n. 110).[^28] For synthetic data, the
context that matters most is the purpose.

| Purpose                                         | Start with                                                  | Before going further                                                   |
| :---------------------------------------------- | :---------------------------------------------------------- | :--------------------------------------------------------------------- |
| Test a new records system, or train staff on it | Simulated records                                           | Nothing from real files is needed                                      |
| Compare programs across agencies                | Shared counts, with small numbers withheld                  | Agree on definitions. Allegheny withholds counts under six (p. 3)[^23] |
| Let a researcher try out an analysis            | A learned file with a completed statement                   | Run the final analysis on real records inside the holder's system      |
| Publish a file for teaching or planning         | A learned file with differential privacy and tested results | A named person approves the release                                    |
| Build a tool that will affect people            | Real records under full governance                          | Show results on real people in each group served                       |
| Help one person                                 | That person's real record                                   | Follow the law and the person's wishes                                 |

Cost belongs in the decision. Urban Institute staff spent more than 250 hours on the Allegheny file. They considered building a tool that would turn any uploaded dataset into a
synthetic one and dropped the idea as infeasible, because each file has to be shaped to its use (p. 30).[^23] The March version imagined ready-made synthetic tools for parishes
and small agencies. That report gives no support for it.

### A One-Page Statement for Any Synthetic File

An institution that offers a synthetic file, or accepts one, can ask for eight answers.

| Field                     | What it states                                                                                    |
| :------------------------ | :------------------------------------------------------------------------------------------------ |
| **Source**                | Whose records, from which dates, or "none: simulated from published statistics"                   |
| **Permission**            | Who approved this use, and for what purpose                                                       |
| **Generator**             | Product, version, and whether differential privacy was used, with its setting (ε)                 |
| **Privacy test**          | Which attack was run, on which people, and the result. A similarity score alone leaves this blank |
| **Removed**               | Fields and groups left out or withheld                                                            |
| **Accuracy**              | Size of the gaps from the real file, for common cases and for rare ones                           |
| **Fit**                   | The uses it was tested for, and the uses it should be kept from                                   |
| **Owner and review date** | The person who answers for it, and when it will be checked again                                  |

Differential privacy makes the privacy test easier to pass and leaves it necessary. The 2025 consensus study advises testing those files too, unless the setting is close to
zero.[^18]

The March version proposed that the CDCF certify synthetic data. It also noted that the Foundation lacks the legal authority and technical capacity to run data infrastructure.
Certifying someone else's privacy claim would call for much of that capacity. A shared, voluntary format asks less and helps sooner, and it follows the principle of the
companion memos: share the evidence and keep the decision local.

---

## What the Church Asks First

Canon law protects each person's right to privacy, in the Latin Church (can. 220) and in the Eastern Churches (CCEO can. 23).[^29] _Antiqua et Nova_ explains what is at stake.
Data can carry personal and relational knowledge, and may touch a person's conscience (n. 90). Because AI can now read a person's habits and ways of thinking from very little,
privacy matters more than it did (n. 92).[^28]

_Magnifica Humanitas_ adds a second concern. Data has many contributors, Pope Leo XIV writes, and it should be managed creatively as a common or shared good, in a spirit of
participation (n. 108).[^27] That cuts two ways. It speaks directly against treating data as something to sell off, and it can also be read as a reason to put useful knowledge
to work for others.

Neither document mentions synthetic data, and no Church rule on it was found. The four lines below are proposals from the author of these sections. The texts cited support them
without stating them.

- **Nothing from confession, in any form.** The seal is inviolable (can. 983 §1), and a confessor may not use what he learned to the penitent's detriment even when nothing
  would be revealed (can. 984 §1).[^30] The proposal applies that rule to datasets: such knowledge should never enter one. Spiritual direction belongs behind the same line. The
  Apostolic Penitentiary calls its confidentiality analogous to the seal and grounds it in the right to privacy.[^31] Pastoral counseling deserves the same care.
- **Sacramental registers stay out of training files.** Counts serve planning well enough.
- **A second use needs its own permission.** A family gave its information to be treated, taught or helped. Training a generator is a different purpose, and the people who gave
  the information, or those who answer for them, should have a say in it.
- **Records about children and people in crisis start with simulation.** Moving to a learned file takes a decision by the competent authority and the one-page statement
  described above.

---

## What Catholic Institutions Could Build

### From standardized ecclesial data

| Use Case                    | Data Source                                   | Applications Unlocked                                                         |
| :-------------------------- | :-------------------------------------------- | :---------------------------------------------------------------------------- |
| **Liturgical Software**     | Shared CLEDR identifiers for all celebrations | Interoperable calendar apps, lectionary tools, liturgical planning systems    |
| **Scripture Applications**  | Shared registry of Catholic Bible editions    | Cross-reference tools, liturgical reading integration, catechetical platforms |
| **Magisterial Research**    | Shared CMDDR identifiers for Church documents | Citation tools, teaching authority databases, theological research platforms  |
| **Diocesan Administration** | Shared identifiers for canonical structures   | Cross-diocesan directories, national reporting, historical research           |

When Catholic software projects build on shared canonical identifiers rather than inventing their own, interoperability becomes the default rather than the exception. A liturgical
calendar app can exchange data with a parish management system. A catechetical platform can reference the same Magisterial documents as a theological research tool. A diocesan
database can interoperate with a national directory. Each shared standard eliminates redundant effort and ensures that the digital representation of the Church's patrimony reflects
the ecclesial unity of what it represents.

---

## Three Tiers of Catholic Data

A critique raised in C-DART 1 session discussions warrants direct acknowledgment: data heterogeneity across legally independent Catholic institutions would make a pooled Catholic
data commons technically unsound. That critique is accurate — but it applies to one category of data, not all of them. The appropriate architecture depends on what kind of data is
being governed.

Catholic data falls into three distinct tiers, each requiring a different infrastructure model.

### Tier 1: Sensitive institutional data — federated, never pooled

Patient records, student files, case management data, parish giving records, and sacramental records pertaining to specific individuals are sensitive data protected by law,
diocesan privacy norms, and pastoral trust. Catholic hospitals, schools, and Charities agencies operate under different legal entities, different regulatory frameworks, and
different diocesan governance structures. Their data schemas, data quality, and data governance norms are incompatible in ways that would produce noise rather than signal if
combined naively.

This data is never the subject of a data commons. Each institution retains full control over its source data. A synthetic file made from that data still draws on real people, so it
moves between institutions only with a completed [one-page statement](#a-one-page-statement-for-any-synthetic-file) and a named person's approval.

### Tier 2: Local institutional data — locally governed, not a commons

Operational data specific to a diocese, school system, or agency — enrollment figures, staffing models, facility data, local program configurations — is not sensitive in the same
way as personal records, but it is specific to the institution that produces it. It falls under the governance of the local institution and is not a candidate for a data commons.

This data benefits from shared standards (so that diocesan systems can interoperate where needed) but remains locally owned and locally governed.

### Tier 3: Universal Church data — a genuine data commons

The Liturgy, the structure of Sacred Scripture, the documents of the Magisterium, Canon Law, the organizational structure of dioceses and parishes — these realities belong to the
universal Church. They are not the private data of any institution. They originate from the Church's universal authority and are shared across every diocese, parish, and Catholic
institution worldwide.

This data is the natural subject of a data commons. The shared baseline — the General Roman Calendar, the canonical books of the Bible, the classification of Magisterial
documents, the directory of dioceses — can be defined, maintained, and served centrally. It is not merely a matter of defining standards that independent projects implement
locally; the data itself can be served from a shared commons, because it represents universal realities that belong to no local institution individually.

Local adaptations exist within this tier: proper calendars for specific dioceses and religious orders, approved vernacular translations of Scripture and liturgical texts, diocesan
supplements to canonical structures. These adaptations fall under the governance of the local bishops' conference or diocese that published them, and many also fall under
copyright — which serves as a legitimate means of protecting both the authority of the local institution and the rights of the publisher charged by that institution with producing
the vernacular adaptation, to whom due compensation may be owed.

The architecture must respect both jurisdiction and copyright. Centrally serving local adaptations does not require that copyrighted material be published as open source. A hybrid
model accommodates both realities:

1. **Federated option.** The local institution serves its own adaptations locally, using CDCF standard schemas for interoperability. The data never leaves the institution's
   infrastructure. This is always available as the default.
2. **Centralized option by agreement.** Following an agreement with the local institution, the CDCF serves the adaptation centrally while protecting the copyrighted data
   according to any norms established by the rights holder — access controls, licensing terms, attribution requirements, or distribution restrictions as the local institution
   sees fit.

Both options operate on the same shared standards and schemas, so downstream software projects interoperate regardless of whether a given adaptation is served locally or
centrally. The distinction is operational (where the data is hosted and under what terms) rather than structural (how the data is represented).

This distinction matters because it determines what the CDCF can and should build. For Tier 1 data, the CDCF can offer a voluntary statement format for synthetic files. For Tier 2
data, the CDCF defines interoperability standards. For Tier 3 data, the CDCF can go further: it can define the reference standards, maintain the authoritative datasets, and serve
the shared baseline as operational infrastructure for the entire Catholic software ecosystem — with local adaptations served centrally where agreements permit, or federated where
they do not.

---

## The CDCF Role Across Data Tiers

The CDCF's bylaws charge it to "coordinate, develop, steward, and disseminate open-source software, data repositories, technical standards, and digital platforms," and its
manifesto describes a "builder commons" dedicated to aggregating, vetting, and communalizing resources for the Catholic Church's digital mission. The three-tier data model maps
directly onto that charter — with the CDCF's role escalating from standard-setting for sensitive data, through interoperability standards for local data, to operational data
stewardship for the shared patrimony of the universal Church.

The same charter sets the terms for that stewardship. It charges the CDCF to collaborate with "the Holy See, Vatican Dicasteries, Bishops' Conferences, dioceses, and other
ecclesial institutions" in the organization, structuring, preservation, and ethical use of ecclesiastical data, and with Catholic universities, ecclesiastical faculties, and
learned societies in the disciplines that study it. Tier 3 data is the Church's own: the CDCF serves it in collaboration with the institutions that govern it and the scholars who
know it, not in their place.

| Data Tier                                | CDCF Role                                                                                                                         |
| :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **Tier 1: Sensitive institutional data** | Offers a voluntary one-page statement format for synthetic files. Certifies no file. Does not hold data.                          |
| **Tier 2: Local institutional data**     | Defines interoperability standards and schema conventions. Does not hold data.                                                    |
| **Tier 3: Universal Church data**        | Defines reference standards, maintains authoritative datasets, and serves the shared baseline with contributed local adaptations. |

For Tier 1, the CDCF can publish the one-page statement as a voluntary format, so that institutions ask the same questions of a synthetic file and can compare the answers. It
would certify no file and hold no data.

For Tier 2, the CDCF contributes interoperability standards: common schemas and conventions that allow locally governed systems to exchange data where needed, without requiring
those systems to pool their data or cede governance to a central authority.

For Tier 3, the CDCF's contribution is qualitatively different. The Foundation is positioned not only to define the canonical identifiers and data representations for the
realities of Catholic life — liturgical celebrations, Scripture editions, Magisterial documents, canonical structures — but to maintain and serve those datasets as operational
infrastructure. The General Roman Calendar, for example, is not merely a standard to be implemented locally; it is a shared dataset that can be served centrally, with local proper
calendars contributed by the dioceses and religious orders that govern them. The same applies to a registry of Catholic Bible editions, a classification of Magisterial documents,
or a directory of dioceses and parishes. The CDCF can serve the universal baseline and, by agreement with the local institutions that govern them, incorporate and serve the local
adaptations — fulfilling its chartered role as steward of data repositories and creating a genuine data commons for the shared patrimony of the Church.

---

## Relationship to the CDCF

The research documented here supports both pillars of the CDCF's mission.

**Project vetting.** Criterion 7 of the [CDCF vetting criteria](../project-governance/project-vetting-criteria.md) says a tool trained on data from Catholic institutions
carries an obligation to them and to the people they serve. Three points follow.

- **A synthetic step keeps that obligation in place.** Training a generator on a school's records is a use of those records. A submitter should disclose it, and the statement
  above gives a form for doing so.
- **The student records row has a gap.** It asks for FERPA compliance, and many Catholic schools are outside FERPA. A better test would name the law that applies and ask for
  written protections where none does.
- **Criterion 5 needs results on real people.** It asks how a tool performs for each group it affects. Accuracy measured on a synthetic file is weakest for exactly those groups.

Whether the CDCF should publish a statement format is a decision for its Board, advised by the Technical and Ecclesial Advisory Councils.

**Standards program.** The [CDCF Standards program](../standards/overview.md) addresses the ecclesial data standardization challenge directly. By establishing shared canonical
identifiers for liturgical celebrations (CLEDR), Magisterial documents (CMDDR), Roman Missal editions (CRMETDR), and future standards for dioceses, Scripture editions, and
canonical structures, the standards program creates the authoritative digital vocabulary that Catholic software projects need.

The three research memos build on one another. The [fragmentation memo](./fragmented-catholic-digital-governance.md) shows what institutions repeat or represent differently for
want of a shared layer. The [governance-as-code memo](./governance-as-code-catholic-technology.md) sorts what software can check from what a person has to judge. This memo asks
what each kind of data can safely be used for.

---

## Limits of This Review

The December 2026 source check covered institutional and synthetic data. The sections on ecclesial data and on Tiers 2 and 3 carry over the Foundation's earlier text and were
not rechecked.

This memo describes federal rules in general terms. State law, contracts and the terms of particular grants can change the answer, so an institution should ask its own counsel.
No hospital, school, agency or parish was interviewed.

The privacy studies attack generators under research conditions. They show what is possible, and they leave open how often anyone tries it in practice. Allegheny is one county,
one year and one method. The test in this memo uses invented people and deliberately simple generators. It shows a mechanism and estimates nothing about real files.

One web search found no U.S. Catholic institution that publicly describes a synthetic data policy. A single search is weak evidence.

Two things would change these conclusions. One is a synthetic file from a Catholic institution, published with attack results and small gaps for rare groups. The other is
federal guidance that says how HIPAA's de-identification standard applies to synthetic data.

---

## Corrections to the March 2026 Version

| The first version said                                                                                                                               | What the check found                                                                                                                                   | Result                              |
| :--------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------- |
| No individual record from a real person is used to generate synthetic data, so none can be traced back                                               | True only of simulated data. Generators that learn from records can reveal people in them (NIST, p. 47)                                                | Withdrawn                           |
| Synthetic data "crossed the production threshold in 2025"                                                                                            | No source                                                                                                                                              | Withdrawn                           |
| NVIDIA's reason for buying Gretel was "explicit"                                                                                                     | NVIDIA declined to comment. The reasoning came from press reports                                                                                      | Withdrawn                           |
| The TechCrunch article was written by Paresh Dave                                                                                                    | Its byline is Kyle Wiggers. It summarizes a report in _Wired_                                                                                          | Corrected                           |
| The VA deployed MDClone nationally, with fidelity validated for clinical AI, and showed that synthetic data can meet federal governance requirements | The cited article announces a partnership and explains the method. It reports no validation. In 2022 the VA said it had no policies on using such data | Withdrawn                           |
| Catholic school records are protected by FERPA                                                                                                       | Most are probably outside it, since the Department of Education says parochial schools generally receive no covered funds                              | Corrected                           |
| Diocesan norms and pastoral trust are what protect social service records                                                                            | Federal and state rules also apply, depending on the program and funder                                                                                | Corrected                           |
| Synthetic data avoids extended review by institutional review boards                                                                                 | Training a generator on identifiable records for research can itself need review                                                                       | Corrected                           |
| No secular institution joins records on the same people across these domains                                                                         | Allegheny County does for several of them, and has published a synthetic version                                                                       | Withdrawn                           |
| Catholic data is inaccessible for AI, and sharing agreements rarely scale                                                                            | Four Catholic systems contribute to a pool of more than 100 million de-identified records                                                              | Withdrawn                           |
| Institutions can generate synthetic files separately and keep the cross-domain view                                                                  | Separate files lose the overlap                                                                                                                        | Withdrawn                           |
| 5.6 million hospital admissions; 5,905 schools; 168 agencies                                                                                         | Nearly 4.5 million admissions; 5,829 schools; 169 agencies                                                                                             | Updated                             |
| The three largest systems have more than 370 hospitals and $90 billion in revenue; central management of schools rose from 2.4 to 18 percent         | Left unchecked, because neither figure bears on the argument                                                                                           | Removed                             |
| The bishops of Latin America called for AI to be evaluated in particular contexts                                                                    | Their document (§3.1) is reporting _Antiqua et Nova_, n. 110. The cited news article does not contain the point                                        | Now cited to its source             |
| The USCCB teaches that AI should "supplement what human beings do"                                                                                   | The words are accurate. They come from a letter by six committee chairmen to congressional leaders                                                     | Removed                             |
| Synthetic data carries out the preferential option for the poor                                                                                      | It describes small and unusual groups least accurately                                                                                                 | Withdrawn                           |
| The CDCF should certify synthetic data                                                                                                               | Certification needs capacity the memo itself said the Foundation lacks                                                                                 | Replaced with a voluntary statement |

_Method note. This revision was researched and drafted with AI assistance (Claude, Anthropic) at the author's direction. The test was written and run with the same assistance.
Church sources were read on the Vatican website and cross-checked in Magisterium AI. The authors are responsible for their own sections._

---

## Appendix: The Test in Python

This script uses only the standard library. It reproduces the figures in [The Overlap Problem](#the-overlap-problem).

```python
import random
from collections import Counter
from itertools import product
from statistics import median

rng = random.Random(20261222)
PEOPLE, RUNS, EPS = 10_000, 400, 1.0
LANG = ["English", "Spanish", "Vietnamese", "Polish", "Haitian Creole", "Tagalog"]
AGE = ["0-17", "18-44", "45-64", "65+"]

def person():
    lang = rng.choices(LANG, [70, 20, 4, 3, 2, 1])[0]
    age = rng.choices(AGE, [25, 35, 25, 15])[0]
    close = rng.random() < 0.06                      # a family with many ties
    touch = lambda p, q: int(rng.random() < (q if close else p))
    return (lang, age, touch(.30, .80), touch(.12, .70), touch(.05, .60), touch(.25, .85))

real = [person() for _ in range(PEOPLE)]             # hospital, school, Charities, parish
CELLS = list(product(LANG, AGE, *[(0, 1)] * 4))

def copier(rows):                                    # redraws whole records it has seen
    c = Counter(rows)
    return [c[x] for x in CELLS]

def chain(rows):                                     # learns each field from the two before it
    tri = [Counter(r[max(0, i - 2):i + 1] for r in rows) for i in range(6)]
    par = [Counter(r[max(0, i - 2):i] for r in rows) for i in range(6)]
    out = []
    for x in CELLS:
        p = 1.0
        for i in range(6):
            d = par[i][x[max(0, i - 2):i]]
            p *= tri[i][x[max(0, i - 2):i + 1]] / d if d else 0
        out.append(p)
    return out

def private(rows):                                   # differential privacy, epsilon = 1
    c = Counter(rows)
    lap = lambda: rng.expovariate(EPS) - rng.expovariate(EPS)
    return [max(0.0, c[x] + lap()) for x in CELLS]

def sample(weights):
    return Counter(rng.choices(CELLS, weights, k=PEOPLE))

truth = Counter(real)
common = [x for x in CELLS if truth[x] >= PEOPLE * .005]
rare = [x for x in CELLS if 0 < truth[x] < PEOPLE * .005]
unique = sorted(x for x in CELLS if truth[x] == 1)

def test(gen):
    err = {"common": [], "rare": []}
    for _ in range(40):
        s = sample(gen(real))
        for name, cells in (("common", common), ("rare", rare)):
            err[name].append(median(abs(s[x] - truth[x]) / truth[x] for x in cells))
    right = 0
    for k in range(RUNS):                            # was this one person in the file?
        t, present = rng.choice(unique), k % 2 == 0
        rows = real if present else [r for r in real if r != t]
        right += (sample(gen(rows))[t] > 0) == present
    return tuple(round(100 * sum(v) / len(v)) for v in err.values()) + (round(100 * right / RUNS),)

if __name__ == "__main__":
    all4 = sum(r[2:] == (1, 1, 1, 1) for r in real)
    totals = [sum(r[i] for r in real) for i in range(2, 6)]
    print("in all four:", all4, "| four separate totals:", totals,
          "| range the totals allow:", max(0, sum(totals) - 3 * PEOPLE), "to", min(totals))
    print("combinations: common", len(common), "rare", len(rare), "held by one person", len(unique))
    for g in (copier, chain, private):
        print(f"{g.__name__:8s} error common %d%%  rare %d%%  guess right %d%%" % test(g))
```

---

## Bibliography

Links for the revised sections were opened on December 22, 2026. Page numbers are the printed ones.

[^1]:
    Catholic Health Association of the United States, _U.S. Catholic Healthcare 2026_ (fact sheet; admissions and visits from the 2024 American Hospital Association survey),
    https://www.chausa.org/docs/default-source/about/catholic-health-care-in-the-united-states.pdf.

[^2]:
    National Catholic Educational Association, "2025–2026 U.S. Catholic School Data" (infographic),
    https://www.ncea.org/common/Uploaded%20files/How%20We%20Serve/Catholic%20School%20Data/2025-26-NCEA-Infographic.pdf.

[^3]: Catholic Charities USA, "2025 Annual Report," April 9, 2026, https://www.catholiccharitiesusa.org/publications/2025-annual-report/.

[^4]:
    Julie Minda, "Truveta Optimizes Use of Data, Artificial Intelligence and Human Ingenuity to Fuel Medical Research," _Catholic Health World_, July 18, 2024,
    https://www.chausa.org/news-and-publications/publications/catholic-health-world/archives/july-2024/truveta-optimizes-use-of-data-artificial-intelligence-and-human-ingenuity-to-fuel-medical-research.

[^5]:
    Lisa Eisenhauer, "De-identified Medical Records Data Is Big Asset for Health Systems," _Catholic Health World_, March 30, 2021,
    https://www.chausa.org/news-and-publications/publications/catholic-health-world/archives/april-2021/de-identified-medical-records-data-is-big-asset-for-health-systems.

[^6]: 45 CFR § 164.502(d), https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.502.

[^7]:
    45 CFR § 164.514(a)–(b), https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-E/section-164.514. The November 2026 rule amends § 164.514(h) and
    leaves these paragraphs unchanged.

[^8]:
    U.S. Department of Education, Student Privacy Policy Office, "To Which Educational Agencies or Institutions Does FERPA Apply?,"
    https://studentprivacy.ed.gov/faq/which-educational-agencies-or-institutions-does-ferpa-apply; 34 CFR § 99.1.

[^9]: 34 U.S.C. § 12291(b)(2)(B), https://www.law.cornell.edu/uscode/text/34/12291. The statute has exceptions, including mandated reports and nonidentifying totals.

[^10]:
    _Code of Canon Law_, can. 535 §4, https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib2-cann460-572_en.html; CCEO, can. 296 §4 (Latin text), linked in
    the note on can. 23.

[^11]:
    45 CFR § 46.102(e), https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-A/part-46/subpart-A/section-46.102. The rule reaches federally supported research and
    institutions that have agreed to apply it more widely, and some studies qualify for exemption.

[^12]:
    U.S. Department of Health and Human Services, "HIPAA Privacy Rule: Changes To Support Coordinated Care and Individual Engagement and Reduce Regulatory Burdens," 91 Fed.
    Reg. 74848 (November 19, 2026), adding 45 CFR § 164.506(c)(6),
    https://www.federalregister.gov/documents/2026/11/19/2026-23429/hipaa-privacy-rule-changes-to-support-coordinated-care-and-individual-engagement-and-reduce.

[^13]:
    Jason Walonoski et al., "Synthea: An Approach, Method, and Software Mechanism for Generating Synthetic Patients and the Synthetic Electronic Health Care Record,"
    _Journal of the American Medical Informatics Association_ 25, no. 3 (2018): 230–238, https://pmc.ncbi.nlm.nih.gov/articles/PMC7651916/.

[^14]:
    Joseph P. Near, David Darais, Naomi Lefkovitz and Gary S. Howarth, _Guidelines for Evaluating Differential Privacy Guarantees_, NIST Special Publication 800-226
    (Gaithersburg, MD: National Institute of Standards and Technology, March 2025), 46–49, https://doi.org/10.6028/NIST.SP.800-226.

[^15]:
    Theresa Stadler, Bristena Oprisanu and Carmela Troncoso, "Synthetic Data – Anonymisation Groundhog Day," _31st USENIX Security Symposium_ (2022),
    https://www.usenix.org/conference/usenixsecurity22/presentation/stadler.

[^16]:
    Georgi Ganev and Emiliano De Cristofaro, "The Inadequacy of Similarity-Based Privacy Metrics: Privacy Attacks Against 'Truly Anonymous' Synthetic Datasets," _46th IEEE
    Symposium on Security and Privacy_ (2025), arXiv:2312.05114v5, https://arxiv.org/abs/2312.05114.

[^17]:
    Zexi Yao, Nataša Krčo, Georgi Ganev and Yves-Alexandre de Montjoye, "The DCR Delusion: Measuring the Privacy Risk of Synthetic Data," arXiv:2505.01524 (May 2, 2025),
    https://arxiv.org/abs/2505.01524.

[^18]:
    Lisa Pilgram et al., "A Consensus Privacy Metrics Framework for Synthetic Data," _Patterns_ 6, no. 10 (2025): 101320, https://pmc.ncbi.nlm.nih.gov/articles/PMC12546437/.
    Recommendation R9 covers differential privacy. The senior author discloses shares in a company that acquired his synthetic data software firm.

[^19]:
    Khaled El Emam, Lucy Mosquera and Jason Bass, "Evaluating Identity Disclosure Risk in Fully Synthetic Health Data: Model Development and Validation," _Journal of Medical
    Internet Research_ 22, no. 11 (2020): e23139, https://pmc.ncbi.nlm.nih.gov/articles/PMC7704280/.

[^20]:
    Kyle Wiggers, "Nvidia Reportedly Acquires Synthetic Data Startup Gretel," _TechCrunch_, March 19, 2025,
    https://techcrunch.com/2025/03/19/nvidia-reportedly-acquires-synthetic-data-startup-gretel/, summarizing a report in _Wired_.

[^21]: Amanda Purnell, "How Synthetic Data Will Improve Veteran Health and Care," VA News, December 2020, https://news.va.gov/81908/synthetic-data-improve-veteran-care/.

[^22]:
    U.S. Department of Veterans Affairs, "The Future of Policy for Synthetic Data in Health Care," VA News, May 1, 2022,
    https://news.va.gov/102749/the-future-of-policy-for-synthetic-data-in-health-care/. One search for a later VA policy found none, so the present position is unknown.

[^23]:
    Madeline Pickens, Jennifer Andre and Gabriel Morrison, _Generating a Fully Synthetic Human Services Dataset: A Technical Report on Synthesis and Evaluation
    Methodologies_ (Washington, DC: Urban Institute, August 31, 2023), https://www.urban.org/research/publication/generating-fully-synthetic-human-services-dataset. The
    programs joined are described at https://analytics.alleghenycounty.us/2023/09/01/generating-a-fully-synthetic-human-services-dataset/.

[^24]:
    Jason A. Thomas et al., "Demonstrating an Approach for Evaluating Synthetic Geospatial and Temporal Epidemiologic Data Utility," _Journal of the American Medical
    Informatics Association_ 29, no. 8 (2022): 1350–1365, https://pmc.ncbi.nlm.nih.gov/articles/PMC8992357/.

[^25]:
    Georgi Ganev, Bristena Oprisanu and Emiliano De Cristofaro, "Robin Hood and Matthew Effects: Differential Privacy Has Disparate Impact on Synthetic Data," _Proceedings
    of the 39th International Conference on Machine Learning_, PMLR 162 (2022): 6944–6959, https://proceedings.mlr.press/v162/ganev22a.html.

[^26]:
    Randi E. Foraker et al., "Spot the Difference: Comparing Results of Analyses from Real Patient Data and Synthetic Derivatives," _JAMIA Open_ (December 14, 2020),
    https://pmc.ncbi.nlm.nih.gov/articles/PMC7886551/.

[^27]:
    Leo XIV, Encyclical Letter _Magnifica Humanitas_ (May 15, 2026), nn. 14, 108,
    https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html.

[^28]:
    Dicastery for the Doctrine of the Faith and Dicastery for Culture and Education, _Antiqua et Nova_ (January 28, 2025), nn. 90–94, 110,
    https://www.vatican.va/roman_curia/congregations/cfaith/documents/rc_ddf_doc_20250128_antiqua-et-nova_en.html.

[^29]:
    _Code of Canon Law_, can. 220, https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib2-cann208-329_en.html; _Code of Canons of the Eastern Churches_
    (CCEO), can. 23 (Latin text), https://www.vatican.va/content/john-paul-ii/la/apost_constitutions/documents/hf_jp-ii_apc_19901018_codex-can-eccl-orient-1.html.

[^30]: _Code of Canon Law_, cann. 983–984, https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib4-cann959-997_en.html.

[^31]:
    Apostolic Penitentiary, _Note on the Importance of the Internal Forum and the Inviolability of the Sacramental Seal_ (June 29, 2019), section 2,
    https://www.vatican.va/roman_curia/tribunals/apost_penit/documents/rc_trib_appen_pro_20190629_forointerno_en.html.
