# Governance-as-Code for Catholic Technology Deployment

|                   |                                                                                                                                                                                                                                        |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Document type** | Research memo                                                                                                                                                                                                                          |
| **Authors**       | Mark Julius Banasihan, Member, Technical Advisory Council. Sections on the Rome Call and on standards compliance by Fr. John R. D'Orazio                                                                                               |
| **First version** | March 7, 2026, for U.S.A. C-DART 1 discussion. Broadened beyond AI in April 2026                                                                                                                                                       |
| **This revision** | December 23, 2026. AI policy sections rewritten; Rome Call and standards sections carried over                                                                                                                                         |
| **Status**        | Working draft. The authors' research; it records no decision of the Technical Advisory Council                                                                                                                                         |
| **Relationship**  | Supplementary research underlying [CDCF Project Vetting Criteria v0.2](../project-governance/project-vetting-criteria.md). Companion to [Fragmented Catholic Digital Governance at Scale](./fragmented-catholic-digital-governance.md) |

---

## Table of Contents

1. [The Problem in One Sentence](#the-problem-in-one-sentence)
2. [What Governance-as-Code Means](#what-governance-as-code-means)
3. [Ten Diocesan Rules, Sorted](#ten-diocesan-rules-sorted)
4. [Where a Rule Can Be Enforced](#where-a-rule-can-be-enforced)
5. [A Small Gate, Tested](#a-small-gate-tested)
6. [When the AI Acts for Itself](#when-the-ai-acts-for-itself)
7. [The Strongest Objection](#the-strongest-objection)
8. [Who Interprets the Rule](#who-interprets-the-rule)
9. [The Gate Decision Record](#the-gate-decision-record)
10. [The Rome Call's Six Principles in This Architecture](#the-rome-calls-six-principles-in-this-architecture)
11. [Application to Standards Compliance](#application-to-standards-compliance)
12. [What Catholic Institutions Can Do Now](#what-catholic-institutions-can-do-now)
13. [Relationship to the CDCF](#relationship-to-the-cdcf)
14. [Limits of This Review](#limits-of-this-review)
15. [Corrections to the March 2026 Version](#corrections-to-the-march-2026-version)
16. [Bibliography](#bibliography)

---

## The Problem in One Sentence

Every employee can read a diocesan AI policy, the software it governs cannot, and so each rule holds only as long as someone remembers it.

The March 2026 version of this memo proposed to close that gap by turning Catholic AI policy into gates that software enforces. Sorting ten actual rules from four diocesan
texts supports a narrower proposal. Software can enforce some of the rules. It can keep proof that others were followed. The rest ask for honesty, attention or moral judgment,
and only a person can supply those.

The version of the idea that survives has three parts: encode what can be checked, record what was decided, and leave judgment with a named person.

The same idea has a second use, and it is the easier of the two. Whether a file follows a published data format is exactly the kind of question software can settle.
For **standards compliance**, governance-as-code verifies that projects conform to CDCF data standards — the shared identifiers and representations for liturgical celebrations,
Magisterial documents, Scripture editions, and canonical structures — automatically and continuously.

---

## What Governance-as-Code Means

Governance-as-code means writing a rule in a form a computer can check, keeping every version of the rule, and having a system stop when the check fails. "No outside app may
read diocesan email without an administrator's approval" can be written that way. The system compares each request with the rule and gives the same answer every time.

That sameness is the attraction. A rule applied by software does not tire, play favorites or forget. It is also the limit, because the software sees only what it has been told.
It can confirm that a form names a reviewer. Whether the reviewer read anything is a different kind of question.

---

## Ten Diocesan Rules, Sorted

The [companion memo](./fragmented-catholic-digital-governance.md) compares the published AI rules of ten U.S. dioceses. The rules below come from four of them and were chosen
to show the range. The last column is this memo's judgment about what software can do with each one.

|                                   | Rule                                                                        | Source                                                                                    | What software can do                                                                                                                                                                                 |
| :-------------------------------- | :-------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A setting can enforce it**      |                                                                             |                                                                                           |                                                                                                                                                                                                      |
| 1                                 | Keep AI assistants out of diocesan email and calendars                      | Biloxi, p. 3.[^1] Little Rock allows it with a supervisor's prior authorization, p. 3[^2] | Block outside apps, or hold each request for an administrator                                                                                                                                        |
| 2                                 | Do not use DeepSeek for work                                                | Biloxi, p. 4                                                                              | Block it on accounts, devices and networks the diocese manages. A personal phone is out of reach                                                                                                     |
| 3                                 | No student use of AI below fifth grade                                      | Columbus, p. 49[^3]                                                                       | Turn tools off for groups of younger students. Columbus also bars discussing AI with them, which no setting reaches                                                                                  |
| **A record can show it was done** |                                                                             |                                                                                           |                                                                                                                                                                                                      |
| 4                                 | Local leadership approves a tool, in writing, before anyone uses it         | Seattle, p. 2[^4]                                                                         | Refuse to list a tool as approved until the approval is on file                                                                                                                                      |
| 5                                 | A supervisor expressly authorizes each employee's use                       | Biloxi, p. 2                                                                              | Keep the authorization and its date                                                                                                                                                                  |
| 6                                 | The vendor's terms on data ownership and retention are reviewed             | Seattle, p. 2                                                                             | Require the terms, their date and a reviewer's name                                                                                                                                                  |
| **Software can do part of it**    |                                                                             |                                                                                           |                                                                                                                                                                                                      |
| 7                                 | Keep confidential information out of AI tools                               | Biloxi, pp. 2, 4                                                                          | Stop a prompt that contains a Social Security number, one of Biloxi's examples. Biloxi's list also covers communications between priest and penitent, and those follow no pattern a filter can match |
| **Only a person can keep it**     |                                                                             |                                                                                           |                                                                                                                                                                                                      |
| 8                                 | A drafted letter must reflect "the actual thought and intent of the author" | Little Rock, p. 2                                                                         | Nothing useful                                                                                                                                                                                       |
| 9                                 | A person reviews AI output before it is used                                | Seattle, p. 3; Biloxi, p. 4                                                               | Log a click. Attention leaves no log                                                                                                                                                                 |
| 10                                | Leaders judge whether a use fits Church teaching and serves the mission     | Seattle, p. 2                                                                             | Keep the reasons once someone has written them                                                                                                                                                       |

Rule 7 deserves a closer look. Microsoft offers a filter that can keep its Copilot assistant from answering a prompt that contains sensitive data such as Social Security
numbers.[^5] The filter recognizes the shape of a number. A pastoral confidence has no shape. An office that installs the filter and considers the rule handled has protected
the number and left the person exposed.

The last three rules carry much of what makes these policies Catholic, and they are the ones software cannot hold. A program that enforced only what it could check would press
hard on the first three and stay silent about the rest. Over time, staff could take the silence for permission. That is an inference about how people respond to rules, and it
is the main reason to say in writing which rules the software leaves to them.

---

## Where a Rule Can Be Enforced

The March version placed its gates in software deployment pipelines, the automated steps a development team uses to release a program. That fits an organization that writes
software. The ten diocesan texts mainly govern products that other companies build and run, such as Copilot, Gemini and MagicSchool. A diocese has no hand in the pipeline that
ships them.

It does have a hand in other places.

| Point of enforcement                                           | Who controls it                              | What it can stop                                               |
| :------------------------------------------------------------- | :------------------------------------------- | :------------------------------------------------------------- |
| **Adoption**, before a tool is approved                        | The diocese, school or parish                | A tool with no review on file, or one whose review has expired |
| **Account**, in the Google or Microsoft administrator settings | Whoever administers the accounts             | An outside app reaching email, files or a child's account      |
| **Action**, as an AI agent tries to do something               | Whoever builds or hosts the agent            | A step the agent was never permitted to take                   |
| **Release**, in a deployment pipeline                          | An organization that writes its own software | A program that fails its required checks                       |

The second row is the one a diocese may already own. In Google's education editions, users marked as under 18 are blocked from outside apps that an administrator has not yet
configured, and access can be set by group.[^6] Microsoft lets an organization require an administrator's approval before an app can reach its data.[^7]

The starting position depends on the account. One Microsoft help page, updated in June 2025, says that by default a user can let an app into their own mailbox.[^7] A newer
page, updated in June 2026, says the default for new organizations now withholds mail and calendar permissions, with an exception for popular mail programs.[^8] Two offices
with the same written rule could therefore have opposite protection. Only a look at the settings will tell.

For this revision, the main AI text of each of the ten dioceses was checked for any instruction to enforce an AI rule through account settings, filters or access controls.
Three were reread in full and seven were searched by keyword. None contains one. Seattle comes closest, assigning its technology team to monitor compliance (p. 3). Some IT
offices may be doing this work without a policy that says so.

---

## A Small Gate, Tested

To see what the adoption gate would catch, a small one was written and run for this memo. It reads a one-page approval record for a fictional classroom product and answers pass
or stop. The rules take about twenty lines of code.

| Case                                                       | Result   |
| :--------------------------------------------------------- | :------- |
| 1. The record is complete                                  | Pass     |
| 2. No one is named as the decision maker                   | Stop     |
| 3. The vendor ships version 4.2 and only 4.1 was reviewed  | Stop     |
| 4. A tool approved for lesson planning is used for grading | Stop     |
| 5. A condition of approval is overdue                      | Stop     |
| 6. The decision was deferred to a higher authority         | Stop     |
| 7. The evidence cites a test that never took place         | **Pass** |
| 8. The reasons field contains the word "fine"              | **Pass** |

Cases 2 through 6 are ordinary lapses, and the gate caught each one. Case 3 may matter most, because a vendor can change a product long after a committee has finished with it.
It works only when someone updates the version in use, so the vendor has to say when the product changes. Cases 7 and 8 passed because the gate checks that a field is filled.
Whether the statement in it is true lies beyond its reach.

A study of failures in systems built from several AI agents found the same weakness in real software. Many of the built-in checkers did only superficial checks, such as
confirming that code compiles. In one example, a chess program passed its checks and was unusable.[^9]

The practical lesson is that a gate protects against forgetting. Protection against a careless or false review comes from people: a second reader, a named signer, and someone
willing to ask to see the test.

### The record and the rules

```yaml
tool: Example Lesson Helper # fictional product
version_reviewed: "4.1"
version_in_use: "4.1"
approved_uses: [teacher lesson planning]
decision: conditional-go # go | conditional-go | no-go | defer
decided_by: Jane Doe, Principal # a named person
reasons: Terms bar training on school data. Spanish output was not tested.
evidence: [vendor terms dated 2026-11-02, staff test log of 2026-11-20]
conditions:
  - what: test Spanish output with two teachers
    due: 2027-02-01
appeal_to: Superintendent of Schools
review_by: 2027-06-30
```

```python
REQUIRED = ["tool", "version_reviewed", "version_in_use", "approved_uses",
            "decision", "decided_by", "reasons", "evidence",
            "appeal_to", "review_by"]

def gate(r, use, today):
    stops = [f"missing: {k}" for k in REQUIRED if not r.get(k)]
    if r.get("decision") not in ("go", "conditional-go"):
        stops.append(f"decision is {r.get('decision')}")
    if r.get("version_in_use") != r.get("version_reviewed"):
        stops.append("version in use was never reviewed")
    if use not in (r.get("approved_uses") or []):
        stops.append(f"use not approved: {use}")
    if r.get("review_by") and r["review_by"] < today:
        stops.append("review date has passed")
    if r.get("decision") == "conditional-go" and not r.get("conditions"):
        stops.append("conditional-go lists no conditions")
    for c in r.get("conditions") or []:
        if c["due"] < today and not c.get("met"):
            stops.append(f"condition overdue: {c['what']}")
    return stops          # an empty list means pass
```

Run on December 22, 2026 with Python 3.13 and PyYAML 6.0. The record is an illustration of the format, offered as a draft.

---

## When the AI Acts for Itself

An AI agent is a program that takes steps on its own, such as sending a message or changing a record. Written instructions to an agent are weak protection, because an agent can
be misled by text it reads along the way.[^10] A check that sits outside the agent, and that the agent cannot argue with, is stronger.

Products of this kind have reached the market. Since March 3, 2026, Amazon has offered a service that examines each action an agent requests and allows or denies it under rules
kept outside the agent's own code.[^11] It covers the traffic routed through it.

Early evidence shows a benefit and a price. In a 2026 preprint, a research team tested its own enforcement system on a standard set of simulated attacks. Compared with careful
prompting alone, successful attacks fell from 14.1 percent to 0.9 percent. The agent's completion of ordinary tasks, with no attack under way, fell from 83.7 percent to 62.5
percent. On a second test set, with different rules, task completion rose. A strict rule can stop good work along with bad, and the balance has to be tested in each setting.

Organizations that run agents also keep people close. In a survey of practitioners, 68 percent of the answers about deployed agents reported ten or fewer steps before a person
steps in. That figure rests on 60 answers from volunteers, so it describes those teams and no wider population.[^12]

Federal guidance is still being written. The National Institute of Standards and Technology lists security controls for agents as work in progress, and its draft update to the
AI Risk Management Framework is open for comment until February 8, 2027.[^13]

---

## The Strongest Objection

_Magnifica Humanitas_, Pope Leo XIV's encyclical dated May 15, 2026, names a danger this design shares. It warns that those who control AI can impose their own moral vision,
which then becomes the "invisible infrastructure" of these systems, and it asks that ethical frameworks be open to discussion and to shared standards of social justice (n.
107).[^14] The March version of this memo offered nearly the same thing as a benefit: governance that becomes part of the infrastructure.

The warning goes further. A technical tool carries choices in what it measures, what it ignores and how it classifies people (n. 104). The exclusion of vulnerable people can
hide behind an appearance of neutrality, where it is hard to contest (n. 103). A gate is a technical tool. It measures some things and ignores others, and to the person it
stops, it can look like a fact of nature.

The encyclical's own terms suggest what a gate would need in order to answer that objection. The following four conditions are this memo's proposal.

1. **Visible.** Each rule is published in ordinary language next to its code, so that anyone affected can read and question it (n. 107).
2. **Owned.** A named person answers for each gate and can override it, with the reason recorded (n. 105). _Antiqua et Nova_ asks for the same clarity, and it places ultimate
   responsibility for decisions made with AI on human decision-makers (n. 44).[^15]
3. **Open to appeal.** Whoever is stopped can ask a person to look again (n. 104).
4. **Correctable from below.** The parishes and schools that live under a rule help shape it and have a way to get it corrected. This applies to a diocese what the encyclical
   says of communities in general: their ability to make choices and corrections needs protecting, with a role larger than oversight after the standards have been set elsewhere
   (n. 109).

The encyclical also warns about handing sensitive decisions over fully to automated systems (n. 102). From that warning this memo draws a boundary of its own. These gates
should judge tools and records. They should never judge a person. A gate that blocks an unreviewed app is a safeguard. A gate that scored a teacher, a patient or a family
seeking help would come close to what the encyclical warns against.

---

## Who Interprets the Rule

Turning a policy into code requires someone to decide what the policy means. Biloxi's policy says whose decision that is. If a question arises about interpreting any provision,
the bishop has "the final word" (p. 6). A programmer who encodes that policy has written an interpretation, and the bishop's reading governs.

Canon law states the principle for laws: authentic interpretation belongs to the legislator or to someone the legislator has entrusted with it (can. 16 §1).[^16] Whether a
diocesan AI policy is a law in that sense depends on how the bishop issued it. A general decree issued by a legislator is one (can. 29). A decree or instruction that applies
existing law is a different kind of act (cann. 31, 34). Canonists would have to say which Biloxi's is. This memo's inference is that the answer changes little here, because on
either reading a programmer's version carries no authority of its own.

Civil lawyers have studied the same problem. A 2021 New Zealand report on writing legislation as computer code concluded that a coded model is one interpretation of what the
law requires and should stay subordinate to the text (p. 3). It also found that a rule calling for discretion can still be modeled if the model leaves a space where a person
decides (p. 48).[^17]

This changes the proposal for a shared baseline. The March version imagined one national schema encoding _Antiqua et Nova_, the U.S. bishops' principles and the _Ethical and
Religious Directives_, which each diocese would adopt and extend. That would put the CDCF, or its programmers, in the position of interpreting all three. A smaller shared layer
avoids the problem. The shared part would be the format: which fields a record has and which checks can be run on it. Each diocese would supply its own rules, approve the way
they are encoded, and correct the code whenever it departs from the text.

Each encoded requirement cites the canon, document or determination it implements, and is labeled as the CDCF's reference encoding, open to correction by the competent
authority. The CDCF would maintain the format in collaboration with Church institutions, Catholic universities and ecclesiastical faculties, and learned societies, as its
bylaws provide (Art. I §2), not on their behalf. The format is voluntary: it offers a baseline institutions can adopt, and it carries no canonical force.

The companion memo arrives at the same place from another direction: share the evidence and keep the decision local.

---

## The Gate Decision Record

The March version called the decision record the most important part of the design, and that judgment holds up. The record is what remains useful when the software is replaced
or was never bought.

It would hold the fields in the example above: the tool and its version, the approved uses, the evidence, the reasons, the person who decided, any conditions and their dates,
the route of appeal and the next review date. Four outcomes cover the choices.

| Decision           | Meaning                      | What the record must show                                  |
| :----------------- | :--------------------------- | :--------------------------------------------------------- |
| **Go**             | Approved for the listed uses | The evidence and the reasons                               |
| **Conditional-go** | Approved, with conditions    | Each condition, who owns it and its due date               |
| **No-go**          | Declined                     | Which requirement failed, and what would change the answer |
| **Defer**          | Sent to a higher authority   | Who will decide, and why it was sent                       |

**Corrections stay visible.** The March version called the record immutable. A more accurate word is append-only: a correction is added and the original remains readable. The
record should hold no personal information about students, patients or parishioners, so that nothing in it needs to be erased.

**Civil law asks for similar records.** Colorado's SB 26-189 applies to covered decisions made on or after January 1, 2027, in areas such as education, employment and health
care. Institutions that use covered systems must keep records for at least three years after a decision, and the statute gives version identifiers and change logs as examples
(C.R.S. § 6-1-1703). Entities covered by the federal health privacy law are largely exempt, with exceptions that include employment decisions.[^18] That privacy law has its own
rule: security policies and required assessments must be documented and kept for six years.[^19] Whether either applies to a given Catholic institution is a question for
counsel.

**Canon law offers a comparison.** The March version grounded the record in canon 1609. That canon governs judges deliberating in a church tribunal, and it requires each
judge's written conclusions to be kept secret (§2), so it is a poor model for a record meant to be read. The canons on administrative acts come closer. Such an act, when it
concerns the Church's public order (the external forum), must be put in writing (can. 37). Before issuing a decree, an authority should gather the necessary information and, as
far as possible, hear those whose rights could be harmed (can. 50), and a decree that decides something is to be written, with at least a summary of its reasons (can. 51).[^16]
The Eastern Code has parallels, and one adds an idea worth borrowing: reasons that would cause harm if made public go into a confidential book, which is shown on request to
whoever hears an appeal (CCEO can. 1519 §2). Those canons bind Church authorities issuing decrees. A CDCF record carries no canonical force, and whether any canon should be
cited as its ground belongs to the Ecclesial Advisory Council.

**The decision should stay close to the work.** DORA, a long-running Google research program on software teams, found that approval by an outside board was associated with
worse delivery performance, and it found no evidence that such approval was associated with fewer failed changes. It recommends review by peers, supported by automated
checks.[^20] The finding comes from surveys of software teams, so it reaches a chancery only by analogy. It fits the design proposed here, in which the check is automatic, the
format is shared and the decision is local.

---

## The Rome Call's Six Principles in This Architecture

The CDCF manifesto adopts the "algor-ethical" vision of the _Rome Call for AI Ethics_ and its six principles.[^21] The Rome Call defines "algor-ethics" as "the ethical use of AI
as defined by the following principles":[^22]

- **Transparency:** "in principle, AI systems must be explainable";
- **Inclusion:** "the needs of all human beings must be taken into consideration so that everyone can benefit and all individuals can be offered the best possible conditions to
  express themselves and develop";
- **Responsibility:** "those who design and deploy the use of AI must proceed with responsibility and transparency";
- **Impartiality:** "do not create or act according to bias, thus safeguarding fairness and human dignity";
- **Reliability:** "AI systems must be able to work reliably";
- **Security and privacy:** "AI systems must work securely and respect the privacy of users."

Principles of this kind are what governance-as-code is for: each can be turned into evidence a project must supply and a check a gate can run. The table below maps each principle
to the [CDCF Project Vetting Criteria](../project-governance/project-vetting-criteria.md) as they stand in v0.2, to where this architecture would enforce it, and to what the
criteria do not yet require.

| Rome Call principle      | Vetting criteria (v0.2)                                                                                                                                              | Enforced in the architecture                                                                      | Not yet explicit in the criteria                                                                                                 |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------- |
| **Transparency**         | C3 (scope and operation; AI extension: training data, which decisions are autonomous); C2 (who decided, through what process)                                        | Gate decision artifact records evidence and rationale; audit trail of every decision              | Explanation of individual outputs to the people they affect, not only documentation of the system                                |
| **Inclusion**            | C5 (vulnerable populations); C1 (service to the universal Church); C8 (deployable at the appropriate level of ecclesial authority)                                   | Schema conditions for the populations a deployment serves                                         | Accessibility requirements (for example, a stated WCAG level)                                                                    |
| **Responsibility**       | C2 (named accountable human); C6 (decision authority, escalation, appeal); C8 (named maintainers)                                                                    | Named owner on every gate decision; escalation and human review triggers as executable conditions | —                                                                                                                                |
| **Impartiality**         | C5 AI extension (subgroup performance analysis, or an acknowledged gap with a plan to close it); C3 AI extension (known distributional limitations of training data) | Subgroup performance thresholds as gate conditions, re-run on every model or data change          | Completed analysis before approval, and bias _mitigation_, not only analysis; bias review for non-AI tools that rank or allocate |
| **Reliability**          | C4 (independent validation); C8 (maintenance and vulnerability response)                                                                                             | Validation and conformance checks in CI/CD; gates re-run on every release                         | Monitoring after deployment, and re-validation when an underlying model changes                                                  |
| **Security and privacy** | C7 (data stewardship by data type); C8 (vulnerability response)                                                                                                      | Data-domain restrictions in the schema; admission controls on what a deployment may access        | Security practices at Gate 1 (disclosure policy, dependency hygiene); privacy obligations beyond the U.S. regimes in C7          |

Every principle has some foothold in the current criteria, but Impartiality, Reliability, and Security and privacy are reached only indirectly, through criteria written for other
purposes. Naming the six principles in the criteria, and closing the gaps in the last column, would let a reviewer, and eventually a gate, check each principle directly.

---

## Application to Standards Compliance

The governance-as-code architecture extends naturally to CDCF data standards compliance.

**Standards compliance.** The same problem applies to digital standards. Even when shared canonical identifiers exist for liturgical celebrations, Magisterial documents, or
Scripture editions, a project can claim compliance without being verified. Without machine-enforceable schemas defining what conformance to a CDCF standard looks like, standards
adoption depends on voluntary discipline rather than architectural enforcement.

When the CDCF defines canonical identifiers for liturgical celebrations (CLEDR), Magisterial documents (CMDDR), or Roman Missal editions (CRMETDR), those standards can be
expressed as machine-readable validation schemas. A liturgical software project that claims conformance to CLEDR can have that claim verified automatically in its build pipeline.
A catechetical platform that references Magisterial documents can validate its identifiers against the CMDDR schema at deployment time.

This shifts standards compliance from a documentation claim ("we follow CDCF standards") to an architectural fact ("our pipeline verifies CDCF standards on every build"). The
CDCF maintains the shared schemas, and each project's build pipeline enforces them — the same architecture that governs deployment ethics also governs data interoperability.

For Catholic institutions, this integration is significant. A project that passes both the vetting criteria gates and the standards conformance gates carries a level of assurance
that no policy document alone can provide: it has been validated against Catholic governance requirements and it interoperates with the shared digital infrastructure of the
Church, both verified by machine-enforceable evidence rather than self-attestation.

---

## What Catholic Institutions Can Do Now

None of these steps needs new software.

1. **Sort the policy.** Mark each rule as one a setting can enforce, one a record can prove, or one that depends on a person. Tell staff which are which.
2. **Look at the account settings.** For every rule in the first group, ask the administrator whether the setting matches the policy today.
3. **Put a version and a review date on every approval.** A shared document with a named owner is enough to begin.
4. **Name two people.** One can override the rule and must record why. The other hears an appeal.
5. **Ask the vendor three questions.** How will you tell us when the product changes? Which outside systems can it reach, and can we turn that off? Can we export a log of what
   it did?

An organization that writes its own software, such as a large health system or a university, can go on to check these records automatically at release.

The flow is not only downward. An institution that writes a rigorous specification, or extends the shared baseline for a local need, has produced something other institutions can
use. Contributing those specifications and extensions back to the commons is how the shared baseline grows from real practice rather than from the CDCF alone.

---

## Relationship to the CDCF

**Project vetting.** Criterion 6 of the [CDCF vetting criteria](../project-governance/project-vetting-criteria.md) asks for a written governance specification covering four
things: the level of authority that decides, the conditions that send a decision higher, the points that trigger human review, and the appeal process. It treats full technical
enforcement as an aspiration at the incubation stage. This memo supports that order. The written specification comes first, and code follows where a rule can bear it.

The Foundation has an open proposal to publish its criteria in machine-readable form with a template for the decision record.[^23] Three findings here bear on it.

- The template should carry the version reviewed and the version in use, since a change between them reopens the question.
- Each criterion should say whether a check can settle it, or whether it calls for a reviewer's judgment.
- The template should ship with test cases, including a false record that passes, so that adopters see the limit for themselves.

Criterion 6 cites canon 1609. The mismatch described above could be raised with the Ecclesial Advisory Council.

The CDCF is a civil nonprofit, and its standards are voluntary. Whether it should maintain a shared record format is a decision for its Board, advised by the Technical and
Ecclesial Advisory Councils.

**Standards compliance.** The [CDCF Standards program](../standards/overview.md) defines the canonical identifiers and data representations that Catholic software projects should
adopt. Governance-as-code provides the enforcement mechanism: standards expressed as machine-readable schemas can be validated automatically, shifting compliance from
self-attestation to architectural verification.

---

## Limits of This Review

The December 2026 source check covered the sections on AI policy. The sections on the Rome Call and on standards compliance carry over the Foundation's earlier text, apart from
one clause, and were not rechecked.

The ten rules were selected to show a range, so the count in each group says nothing about how often such rules occur. Sorting them was a judgment, and another reader could
place some differently. No IT office was interviewed.

The keyword search for technical instructions left out Orange's diocesan guidebook, which could not be searched for this revision, and Philadelphia's separate technology
policy. Orange's school guidelines were included. Vendor settings were read in public help pages and will change.

The sample gate was tested on eight cases that its author chose. That shows how it behaves and cannot show how it would perform in an office.

One web search found no Catholic institution that publicly describes enforcing its AI policy in code. A search that finds nothing is weak evidence, and health systems in
particular may be doing this privately. A diocese that already enforces its AI rules through settings, or a trial in which a record gate failed to catch ordinary lapses, would
change this memo's conclusions.

---

## Corrections to the March 2026 Version

| The first version said                                                                                  | What the check found                                                                                                                             | Result                                             |
| :------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------- |
| Authors of two cited papers include Percy Liang, Diyi Yang, James Zou and others                        | None of those three appears on either paper; both author lists were wrong                                                                        | Corrected                                          |
| 306 practitioners across 26 domains, with 68 percent of agents running ten or fewer steps               | 306 is the full survey. The 68 percent rests on 60 answers about deployed agents                                                                 | Corrected                                          |
| Multi-agent failure research shows the importance of deterministic gates                                | The paper studies failures inside AI systems. It finds that explicit checks help and that superficial ones miss failures                         | Restated                                           |
| AI governance frameworks share three gaps, one per law in a table                                       | The paper concerns AI companies' internal use of their own systems and maps all three gaps across all four frameworks. One of the four is a bill | Removed                                            |
| EU AI Act duties for high-risk systems take effect in 2026 and create pressure on Catholic institutions | Those duties moved to December 2, 2027 and August 2, 2028.[^24] The memo's scope is the United States                                            | Removed                                            |
| Canon 1609 requires deliberative processes to produce written conclusions, and the record implements it | The canon governs tribunal judges and keeps their conclusions secret                                                                             | Replaced with cann. 37, 50 and 51, as a comparison |
| The USCCB warns that AI can be misused to undermine dignity and truth, so records should be immutable   | Six committee chairmen wrote to congressional leaders. The sentence concerns deepfakes and falsehoods (p. 2)[^25]                                | Removed                                            |
| A failure caused by an outdated policy document is "documented in enterprise deployments"               | The source opens with an illustrative scenario. It has three authors, one was named, and the March text followed its wording too closely[^26]    | Removed                                            |
| COMECE mandates internal control principles                                                             | The quotation is accurate. It comes from a statement of principles by COMECE's Commission on Ethics[^27]                                         | Removed                                            |
| Pope Francis's address of February 28, 2020 is the source of "a point of reference for digital ethics"  | The words are in the _Rome Call_ document, and the sentence goes on to name the environment. The cited link returned an error                    | Removed                                            |
| Gates belong in deployment pipelines and Kubernetes controllers                                         | The ten dioceses mainly use products built by others                                                                                             | Replaced with four points of enforcement           |
| Three technical layers match the three levels of capacity Catholic organizations have                   | No source                                                                                                                                        | Withdrawn                                          |
| Very few Catholic institutions have version-controlled governance schemas                               | No source                                                                                                                                        | Replaced with what was searched and found          |
| One shared canonical schema would encode Church teaching for every diocese                              | Encoding is interpretation, which belongs to the competent authority. CDCF standards carry no canonical force                                    | Replaced with a shared format                      |
| Governance records are immutable                                                                        | A correction has to be possible                                                                                                                  | Reworded as append-only                            |
| Orange wrote a council charter                                                                          | The texts found are school guidelines and a guidebook                                                                                            | Corrected                                          |

_Method note. This revision was researched and drafted with AI assistance (Claude, Anthropic) at the author's direction. The sample gate was written and run with the same
assistance. Church sources were read on the Vatican website and cross-checked in Magisterium AI on December 22, 2026. The authors are responsible for their own sections._

---

## Bibliography

Links for the revised sections were opened on December 22, 2026. Page numbers are the printed ones.

[^1]:
    Diocese of Biloxi, _Decree of Promulgation: Policy of the Diocese of Biloxi Regarding the Use of Artificial Intelligence_, signed by Bishop Louis F. Kihneman III,
    December 16, 2025, effective January 1, 2026, https://gulfpinecatholic.com/wp-content/uploads/2025/12/Decree-Use-of-Artificial-Intelligence-Jan-2026.pdf.

[^2]:
    Diocese of Little Rock, _Guidelines on the Use of Artificial Intelligence (AI)_, revised August 2026,
    https://arkansas-catholic.org/wp-content/uploads/2026/10/DOLR_Generative_Artificial_Intelligence_guidelines_Revised_2026.01.pdf.

[^3]:
    Diocese of Columbus, Office of Catholic Schools, "Policy 6520: Artificial Intelligence (AI)," in _6000 Series: Instruction_, effective July 2024, revised May 2026, 47–52,
    https://education.columbuscatholic.org/wp-content/uploads/2026/05/6000s-Policies_5.20.2026.pdf.

[^4]: Archdiocese of Seattle, _Archdiocesan AI Policy_, April 2026, https://archseattle.org/wp-content/uploads/2026/04/AOS-AI-Policy-Parishes-and-Schools-2026.pdf.

[^5]:
    Microsoft, "Learn about Using Microsoft Purview Data Loss Prevention to Protect Interactions with Microsoft 365 Copilot, Copilot Chat, and Cowork," Microsoft Learn,
    https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about. Some of these controls require a particular license.

[^6]:
    Google, "Manage Access to Unconfigured Third-Party Apps for Users Designated as under 18," Google Workspace Help, https://support.google.com/a/answer/13288950; Google,
    "Control Access to Google Services by Age," Google Workspace Help,
    https://knowledge.workspace.google.com/admin/getting-started/editions/control-access-to-google-services-by-age. Both features are limited to Google Workspace for Education
    editions.

[^7]:
    Microsoft, "Configure How Users Consent to Applications," Microsoft Learn, updated June 24, 2025,
    https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent.

[^8]:
    Microsoft, "Manage App Consent Policies," Microsoft Learn, updated June 17, 2026,
    https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-app-consent-policies.

[^9]:
    Mert Cemri, Melissa Z. Pan, Shuyi Yang, Lakshya A. Agrawal, Bhavya Chopra, Rishabh Tiwari, Kurt Keutzer, Aditya Parameswaran, Dan Klein, Kannan Ramchandran, Matei
    Zaharia, Joseph E. Gonzalez, and Ion Stoica, "Why Do Multi-Agent LLM Systems Fail?," arXiv:2503.13657, version 3, October 26, 2025, https://arxiv.org/abs/2503.13657.

[^10]:
    Nils Palumbo, Sarthak Choudhary, Jihye Choi, Guy Amir, Prasad Chalasani, Isil Dillig, and Somesh Jha, "Formal Policy Enforcement for Agentic Systems," arXiv:2602.16708,
    version 4, October 12, 2026, https://arxiv.org/abs/2602.16708. The attack and task figures come from the AgentDojo benchmark; the second test set is τ²-Bench.

[^11]:
    Amazon Web Services, "Policy in Amazon Bedrock AgentCore Is Now Generally Available," March 3, 2026,
    https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available.

[^12]:
    Melissa Z. Pan, Negar Arabzadeh, Riccardo Cogo, Yuxuan Zhu, et al., "Measuring Agents in Production," arXiv:2512.04123, version 4, June 4, 2026, accepted at the 43rd
    International Conference on Machine Learning, fig. 7(a), https://arxiv.org/abs/2512.04123.

[^13]:
    National Institute of Standards and Technology, "SP 800-53 Control Overlays for Super Intelligence Systems," project page updated December 14, 2026,
    https://csrc.nist.gov/projects/cosis; National Institute of Standards and Technology, "NIST Drafts Updated Super Intelligence Risk Management Framework, Seeks Public
    Comment," December 9, 2026, https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks. Under Executive Order
    14434 of September 29, 2026, federal agencies now write "super intelligence" for "artificial intelligence."

[^14]: Leo XIV, _Magnifica Humanitas_, encyclical letter, May 15, 2026, https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html.

[^15]:
    Dicastery for the Doctrine of the Faith and Dicastery for Culture and Education, _Antiqua et Nova: Note on the Relationship Between Artificial Intelligence and Human
    Intelligence_, January 28, 2025, https://www.vatican.va/roman_curia/congregations/cfaith/documents/rc_ddf_doc_20250128_antiqua-et-nova_en.html.

[^16]:
    _Code of Canon Law_, English translation, Vatican website: can. 16, https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib1-cann7-22_en.html; cann.
    29–34, https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib1-cann29-34_en.html; cann. 37 and 50–51,
    https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib1-cann35-93_en.html; can. 1609,
    https://www.vatican.va/archive/cod-iuris-canonici/eng/documents/cic_lib7-cann1501-1670_en.html. These are canons of the Latin Church. The parallels in the _Code of Canons
    of the Eastern Churches_ (CCEO) are cann. 1292, 1498, 1514, 1517 and 1519, Latin text,
    https://www.vatican.va/content/john-paul-ii/la/apost_constitutions/documents/hf_jp-ii_apc_19901018_index-codex-can-eccl-orient.html.

[^17]:
    Tom Barraclough, Hamish Fraser, and Curtis Barnes, _Legislation as Code for New Zealand: Opportunities, Risks, and Recommendations_ (Brainbox and the New Zealand Law
    Foundation, March 2021), https://www.lawfoundation.org.nz/wp-content/uploads/2021/03/Legislation-as-Code-9-March-2021-for-distribution.pdf.

[^18]:
    Colorado General Assembly, SB 26-189, "Automated Decision-Making Technology," signed act, May 14, 2026, https://leg.colorado.gov/bills/sb26-189. For record keeping, see
    C.R.S. § 6-1-1703 (pp. 10–11 of the act); for the exemption, pp. 20–21; for applicability, pp. 23–24.

[^19]:
    Policies and Procedures and Documentation Requirements, 45 C.F.R. § 164.316(b),
    https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.316.

[^20]:
    DORA, "Streamlining Change Approval," updated October 30, 2025, https://dora.dev/capabilities/streamlining-change-approval/. The page reports findings from the _2019
    State of DevOps Report_.

[^21]: Catholic Digital Commons Foundation, _Manifesto_, "Theology driving Technology," https://catholicdigitalcommons.org/about/manifesto.

[^22]:
    Pontifical Academy for Life, Microsoft, IBM, FAO, and Italian Ministry of Innovation, _Rome Call for AI Ethics_, Rome, February 28, 2020,
    https://www.romecall.org/wp-content/uploads/2022/03/RomeCall_Paper_web.pdf.

[^23]:
    "Vetting Criteria: Align Version Numbers, Add Evaluation Questions for C3–C8, Publish a Machine-Readable Form," issue 80, CatholicOS/foundation-docs,
    https://github.com/CatholicOS/foundation-docs/issues/80. The author has commented in support of the proposal.

[^24]:
    Regulation (EU) 2024/1689, art. 113, as amended by Regulation (EU) 2026/1744, consolidated text of July 27, 2026, European Commission AI Act Service Desk,
    https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113.

[^25]:
    United States Conference of Catholic Bishops, _Joint Letter on Artificial Intelligence Principles and Priorities_, June 9, 2025,
    https://www.usccb.org/resources/joint-letter-artificial-intelligence-principles-and-priorities.

[^26]:
    Jaswant Singh, Naresh Nayar, and Rick Hamilton, "Data Governance for AI Must Be Executable," _Jaswant's Substack_, March 4, 2026,
    https://bagheljas.substack.com/p/data-governance-for-ai-must-be-execu.

[^27]:
    Commission on Ethics of COMECE, _A European Call for Responsibility: Ethical Demands for a Human-Centric Artificial Intelligence_, February 2, 2024, 2,
    https://www.comece.eu/wp-content/uploads/sites/2/2024/02/Statement-01022024-COMECE-on-EU-AI-Act-EN.pdf.
