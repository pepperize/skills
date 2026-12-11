# Research: ISO/IEC/IEEE 42010, ATAM, TOGAF for `pruner`

Date: 2026-12-11. Secondary sources only. Paraphrased, URLs per claim.

**Access notes.** These were unreachable: iso-architecture.org (socket closed), pubs.opengroup.org TOGAF 9/10 chapters (now behind an Open Group SSO login), the SEI report PDFs as text, the BCS and SMU pages (403), and all of reddit.com (the search provider blocks it, so no Reddit threads could be read or cited). The "Practitioner opinions" section therefore uses dev.to, InfoQ, heise, codecentric, Goodreads, Red Hat, Dice and lecture notes. Claims marked **[unverified]** come from the earlier memory pass and could not be confirmed against a source this time.

---

## 1. ISO/IEC/IEEE 42010

### Lineage and editions
- IEEE 1471:2000 → ISO/IEC 42010:2007 (identical) → ISO/IEC/IEEE 42010:2011 → 2nd edition, November 2022. The standard separates an *architecture* from an *architecture description* (AD). https://en.wikipedia.org/wiki/ISO/IEC_42010
- The goals of the 2011 revision included capturing architecture decisions and defining correspondences for consistency between models and views. https://en.wikipedia.org/wiki/ISO/IEC_42010
- The 2022 scope covers requirements for ADs, for architecture description frameworks (ADFs) and for architecture description languages (ADLs). https://en.wikipedia.org/wiki/ISO/IEC_42010

### Conceptual model (as found in secondary sources)
- **Entity of interest (EoI):** the thing being described. It was "system of interest" in 2011. https://noraonline.nl/wiki/ISO_42010
- **Stakeholders:** parties with an interest in the EoI. **Concerns:** their interests, e.g. performance, security, maintainability. https://quality.arc42.org/standards/iso-42010 Concerns are often non-technical, e.g. cost, schedule, process. https://en.wikipedia.org/wiki/Software_architecture_description
- **Viewpoint:** the conventions for building, depicting and analysing a view (its stakeholders, concerns, notations, model kinds). **View:** the architecture as seen from one viewpoint, addressing specific concerns. https://quality.arc42.org/standards/iso-42010, https://en.wikipedia.org/wiki/IEEE_1471
- Since 2022, one viewpoint governs one or more views. https://noraonline.nl/wiki/ISO_42010
- **Model kinds / view components:** in 2022 "architecture model" became *view component*. Model-based components are governed by model kinds, non-model-based ones are documented by a *legend* (so prose or tables count). https://noraonline.nl/wiki/ISO_42010
- **AD elements and correspondences:** an AD element is any identified part of an AD (stakeholder, concern, view, viewpoint, and so on). A correspondence is a named relation between AD elements. An AD can itself be an element of another AD, e.g. to compare alternatives. https://noraonline.nl/wiki/ISO_42010
- The 2011 edition grouped correspondences and correspondence rules under "architecture relations" (5.7), and rationale and decision recording under "architecture rationale" (5.8). https://www.din.de/de/mitwirken/normenausschuesse/nia/veroeffentlichungen/wdc-beuth:din21:148454840/toc-1861741/download (TOC; clause numbers via the search snippet)
- **Decisions and rationale:** key choices plus a justification that links them to concerns. https://quality.arc42.org/standards/iso-42010 Avgeriou and Hilliard brought decisions into 42010:2011. https://www.mit.edu/~richh/writings/doc-framework-decisions.pdf
- **New in 2022:** *aspects* and *stakeholder perspectives* are formally defined. "Architecture framework" was renamed ADF, to set it apart from the evaluation frameworks of 42030. https://noraonline.nl/wiki/ISO_42010
- **Also in 2022:** model kinds became a separate conformance case, ER diagrams replaced UML in the standard's own notation, and Annex F shows how existing ADFs can conform. https://noraonline.nl/wiki/ISO_42010
- One Dutch reviewer (ICTU) saw no fundamental differences between 2011 and 2022. https://noraonline.nl/wiki/ISO_42010

### What a conforming AD must contain
- **IEEE 1471** required six things: (1) identification, version and overview; (2) stakeholders and their concerns; (3) a specification of each chosen viewpoint, with the reason it was chosen; (4) one or more views; (5) a record of known inconsistencies; (6) a rationale for the architecture. https://en.wikipedia.org/wiki/IEEE_1471
- **42010:2011/2022** keep this core and add, per the TOC and change lists:
  - correspondences and correspondence rules: https://www.din.de/de/mitwirken/normenausschuesse/nia/veroeffentlichungen/wdc-beuth:din21:148454840/toc-1861741/download
  - recorded decisions and rationale: https://quality.arc42.org/standards/iso-42010
  - model kinds (2022): https://noraonline.nl/wiki/ISO_42010
  - **[unverified]** the exact normative "shall" list of 2011 clause 5 / 2022 clause 6.
- The standard fixes *content*, not form or order. Content may be spread over any chapters, and partial ADs during development can conform. It does not prescribe a process. https://noraonline.nl/wiki/ISO_42010
- It prescribes no set of viewpoints. https://www.preprints.org/frontend/manuscript/97fa5ea25c8c536430dc74eafb451d1b/download_pub (via search snippet)

### How lightweight teams apply it
- Practitioners describe it as very formal and generic, with no diagram or template guidance. It is normally applied *through* arc42, 4+1 or Views and Beyond. Small SaaS teams are advised to use C4, ADRs and Markdown, and to add 42010 only when regulation requires it. https://dev.to/adityasatrio/comparing-software-architecture-documentation-models-and-when-to-use-them-495n
- arc42 presents itself as "travel light" and advises documenting only what stakeholders need, asking them one by one. https://docs.arc42.org/home/, https://leanpub.com/read/arc42inpractice/chapter-vii (via search snippets)
- The concerns are the key index for choosing views and analyses. https://en.wikipedia.org/wiki/IEEE_1471
- Typical viewpoint library: functional, information, module, component-and-connector, concurrency/runtime, deployment, security, performance. https://en.wikipedia.org/wiki/Software_architecture_description

---

## 2. ATAM (SEI) and lightweight variants

### Phases and steps
- **Phase 0, partnership and preparation:** a few weeks. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **Phase 1, steps 1–6:** about one day with the evaluation team and decision makers, then a 2–3 week pause. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **Phase 2:** recap, then steps 7–9 with all stakeholders, about two days. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **Phase 3, follow-up:** report and post-mortem, about one week. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **The nine steps:** https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html, https://en.wikipedia.org/wiki/Architecture_tradeoff_analysis_method
  1. Present ATAM.
  2. Present business drivers.
  3. Present the architecture.
  4. Identify architectural approaches.
  5. Generate the utility tree.
  6. Analyse approaches against the top scenarios.
  7. Brainstorm and prioritise scenarios. Each stakeholder gets votes equal to 30% of the scenario count.
  8. Analyse again.
  9. Present results, with risks grouped into themes and tied to business drivers.
- A full ATAM takes 4–8 days with 8–20 people. https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/ The textbook suggests 12–15 stakeholders for large systems. https://s2.smu.edu/~lghuang/CS7319/notes/SAP4%20Chapter%2021.pdf (via search snippet)

### Utility tree
- **Structure:** root "Utility" → quality attributes (usually 4–8) → refinements (2–4 each) → leaf scenarios (1–3 each). https://dmccreary.github.io/atam/chapters/07-utility-trees-prioritization/
- **Ratings:** each leaf gets *importance* (H/M/L, a business call by stakeholders) and *difficulty* (H/M/L, the architect's estimate). https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html, https://dmccreary.github.io/atam/chapters/07-utility-trees-prioritization/
- **Triage:** https://dmccreary.github.io/atam/chapters/07-utility-trees-prioritization/
  - (H,H) leaves are analysed first.
  - (H, L/M) leaves are checked and recorded as non-risks.
  - (M,H) leaves are "time bombs": write down when they would become (H,H).
  - A healthy tree has about 5–12 (H,H) leaves.
  - Don't average disagreements. Instead, ask each person what failure would cost.

### Quality attribute scenario (six parts)
- **The parts:** source of stimulus, stimulus, environment, artifact, response, response measure. https://people.ece.ubc.ca/matei/EECE417/BASS/ch04lev1sec3.html, https://dmccreary.github.io/atam/chapters/06-quality-attribute-scenarios/
- Without a response measure a scenario is a wish, not a requirement. https://dmccreary.github.io/atam/chapters/06-quality-attribute-scenarios/
- *General* scenarios are templates; *concrete* ones carry literal values. Not every concrete scenario needs all six parts. https://people.ece.ubc.ca/matei/EECE417/BASS/ch04lev1sec4.html (via search snippet)

### Analysis outputs
- **Sensitivity point:** a decision that strongly affects one quality response, e.g. the number of DB clients affects transactions per second. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **Tradeoff point:** a sensitivity point that affects more than one quality attribute, often in opposite directions. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html, https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/
- **Risk:** a decision that may give unacceptable quality responses. **Non-risk:** a decision judged sound for its goals. Every sensitivity or tradeoff point should end up classed as risk or non-risk. https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
- **Risk theme:** related risks grouped into one systemic concern and tied to a business driver. https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/
- **Outputs:**
  - the prioritised utility tree, the catalogue of approaches, and approach-specific questions: https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html
  - risks with the scenario, decision, evidence and mitigation for each: https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/
  - non-risks, sensitivity and tradeoff points, and risk themes: https://people.ece.ubc.ca/matei/EECE417/BASS/ch11lev1sec3.html, https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/
- **SEI data (31 projects):** modifiability is the top concern (about 25%). Then come performance, interoperability, availability and usability. Deployability shows up only in later IT projects. https://www.infoq.com/articles/atam-quality-attributes

### Lightweight variants
- **Lightweight ATAM:** skips steps 1, 7 and 8 and assumes the team knows ATAM. Under 6 hours in total: about 15 minutes for each of steps 2–6, 30 minutes for step 9. It has not been validated. https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/
- **ARID (SEI):** combines active design reviews with ATAM for intermediate designs that lack full documentation. The design is reviewed by the programmers who will use it. https://www.sei.cmu.edu/library/active-reviews-for-intermediate-designs/ It takes about half a day with 3–6 people. https://dmccreary.github.io/atam/chapters/03-atam-introduction-process/
- **QAW (SEI):** described by the SEI as a "lightweight" ATAM. It ends with prioritised, refined scenarios that can seed an ATAM. https://www.sei.cmu.edu/library/quality-attribute-workshop-collection/ (via search snippet)
- **Mini-QAW (Keeling, de Gooijer, Chaparro):** a shortened QAW built around a quality attribute *web*, a radar chart of about 5–6 attributes. Raw scenarios are informal, and the six-part form is used only when refining. https://re-magazine.ireb.org/articles/discover-quality-requirements-with-the-mini-qaw
  - Agenda: intro (10 min), taxonomy (15), empathy map for absent stakeholders (15), scenario brainstorm (30 min to 2 h), dot vote with n/3+1 dots each (5), refine (rest).
  - Follow-up review of about 1 h one to two weeks later.
- **PBAR (pattern-based review):**
  - Steps: (1) top quality attributes, (2) sketch the architecture, (3) name the patterns, (4) check patterns against the attributes, (5) list issues.
  - Meetings take well under an hour, under 2 staff-days in total, against about 32 staff-days for a small ATAM.
  - Output: a short summary and about 4 issues per project.
  - Weak on emergent interaction issues.
  - https://www.infoq.com/articles/ieee-pattern-based-architecture-reviews
- **DCAR (decision-centric review):** treats decisions as first-class. Decisions are captured like ADRs, mapped to their *forces*, and rated green/yellow/red. One-day workshop, under 5 person-days. https://heise.de/-10355745, https://core.ac.uk/download/232458508.pdf (via search snippet)
- **LASR:**
  1. Mission statement.
  2. Top 3–5 quality goals, each with a 0–100 target.
  3. Risk cards in eight categories, each risk tied to a goal.
  4. ATAM-style discussion only where uncertainty is high.
  - The result is a radar of target vs. assessed, with gaps in red. https://heise.de/-10355745
- **Pre-mortem:** "imagine it failed, why?" Gives risk clusters in about 2 h. https://heise.de/-10355745
- **Adoption:** practitioners avoid evaluation because it feels heavyweight, and even the lightweight methods are rarely adopted. Main barriers: needing documentation up front, poor agile fit, weak repeatability. https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/
- Dev teams get impatient when the requirements discussion pushes technology talk late. https://heise.de/-10355745 (via search snippet)
- **Agile adaptation proposed by the SEI:**
  - use the top quality concerns as checklists in each increment;
  - brainstorm quality deficiencies in retros;
  - turn concerns into review questions, such as "did this decision hurt another concern?".
  - https://www.infoq.com/articles/atam-quality-attributes

### A 1–2 hour version (synthesised from the above)
- 10 min: business drivers and mission.
- 15 min: quality web or utility tree (top 3–5 attributes).
- 30–45 min: 5–8 concrete scenarios, rated H/M/L.
- 30 min: walk the (H,H) scenarios through the architecture or decisions, recording sensitivity points, tradeoff points, risks and non-risks.
- 10 min: group risks into themes.
- This matches the time budget of Lightweight ATAM (https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/), the PBAR meeting length (https://www.infoq.com/articles/ieee-pattern-based-architecture-reviews) and the mini-QAW agenda (https://re-magazine.ireb.org/articles/discover-quality-requirements-with-the-mini-qaw).

---

## 3. TOGAF (10th edition)

### Structure and ADM
- **10th edition:** April 2022, with Technical Corrigendum 1 in May 2025. https://dotwork.com/enterprise-architecture/togaf
  - Six *Fundamental Content* documents: Introduction and Core Concepts, ADM, ADM Techniques, Applying the ADM, Architecture Content, EA Capability and Governance.
  - Faster-changing *Series Guides*, plus the TOGAF Library.
- The Open Group site confirms the Fundamental Content / Series Guides split and the claimed fit for agile enterprises. https://www.opengroup.org/togaf
- **ADM phases:** Preliminary (tailor the framework, set principles), then A–H, with Requirements Management at the centre. https://dotwork.com/enterprise-architecture/togaf, https://learning.sap.com/courses/introducing-enterprise-architecture-frameworks/evaluating-the-togaf-architecture-development-method (via search snippet)
  - A: vision and Statement of Architecture Work.
  - B: business architecture.
  - C: information systems (data and application).
  - D: technology.
  - E: opportunities and solutions.
  - F: migration planning.
  - G: implementation governance.
  - H: architecture change management.
- The ADM is iterative, not a waterfall, and has no mandated order. https://pubs.opengroup.org/togaf-standard/adm/chap01.html (via search snippet) It is meant as a generic reference method to be tailored. https://dotwork.com/enterprise-architecture/togaf
- B, C and D share the same step pattern: baseline, target, gap analysis. https://dotwork.com/enterprise-architecture/togaf, https://circle.visual-paradigm.com/docs/togaf-adm-guide-through/ (via search snippet)

### Content metamodel, building blocks, repository
- **Content metamodel:** defines every building block type and how the types relate. https://pubs.opengroup.org/togaf-standard/architecture-content/index.html (via search snippet) It was added in TOGAF 9, and Wikipedia notes "some problems with the Metamodel". https://en.wikipedia.org/wiki/The_Open_Group_Architecture_Framework
- **ABB:** a required capability, which shapes the specification of SBBs. **SBB:** a concrete component, vendor or home-grown, that realises an ABB. https://pubs.opengroup.org/architecture/togaf90-doc/m/chap37.html (via search snippet), https://support.unicomsi.com/manuals/systemarchitect/114111/Architecting_and_designing/TOGAF1307927.html (via search snippet)
- **Enterprise Continuum:** an Architecture Continuum of reusable assets and a Solutions Continuum of SBBs. https://en.wikipedia.org/wiki/The_Open_Group_Architecture_Framework
- **Architecture Repository:** includes the Architecture Landscape, Reference Library, Standards Information Base, Architecture Requirements Repository and Governance Log. https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html (via search snippet)
- **Decision log:** TOGAF has no separate artifact by that name that I could find. The closest is the *Governance Log*, which records governance activity. **[unverified]** The 9.x Governance Log includes a decision log and compliance assessments.

### Architecture principles template
- **Name:** memorable, with no technology platform in the name or statement.
- **Statement:** an unambiguous rule.
- **Rationale:** the business benefit.
- **Implications:** the requirements, costs and tasks that follow, possibly speculative.
- Sources for the four fields: https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap20.html (via search snippet), https://togaf.visual-paradigm.com/2025/01/21/comprehensive-guide-to-applying-architecture-principles-in-togaf-adm/
- Worked example "Business Continuity": the statement is that operations continue despite system interruptions, and the implication is that interruption risks must be identified up front. https://togaf.visual-paradigm.com/2025/01/21/comprehensive-guide-to-applying-architecture-principles-in-togaf-adm/
- **[unverified]** The five criteria for a good set of principles: understandable, robust, complete, consistent, stable.

### Views and viewpoints
- TOGAF borrows the stakeholder/concern/viewpoint/view vocabulary that 42010 standardises. Wikipedia lists TOGAF next to arc42, C4 and 4+1 as frameworks. https://en.wikipedia.org/wiki/Software_architecture_description
- **[unverified]** TOGAF 10's own viewpoint catalogue and stakeholder map; the TOGAF 10 pages were behind a login.

---

## 4. Practitioner opinions

Reddit could not be reached (the search API refuses reddit.com), so none of the r/softwarearchitecture, r/ExperiencedDevs or r/EnterpriseArchitect threads are cited here. A manual look is worthwhile if Reddit is a must.

**TOGAF**
- It is rarely used "pure". Practitioners merge, drop or rename phases and artifacts, and one cut it down to four phases without naming TOGAF to the client. "Do not customize the customer to suit the needs of the framework." It is a good overview of lifecycle concerns, not a rulebook. https://www.codecentric.de/wissens-hub/blog/togaf-in-der-praxistogaf-applied-2
- Heavy if applied blindly, but teams still need *a* method: clear roles, explicit decision tracking, agreed deliverables. The author pitches QTAM as the slim version. https://dev.to/tmorin/myth-7-frameworks-like-togaf-are-too-heavy-so-we-dont-need-a-method-8cb
- **Keep:**
  - principles with rationale and implications;
  - a two-page vision;
  - gap analysis;
  - dated transition states;
  - light compliance checks.
- **Defer:**
  - full baselines;
  - full B–D depth for small changes;
  - formal architecture contracts;
  - maturity assessments.
- The real risk of trimming is losing the trace from principle to gap to work to compliance check. https://dotwork.com/enterprise-architecture/togaf
- It fits very big systems in very big companies, and the software is only one part of the whole. https://www.redhat.com/architect/togaf (via search snippet)
- Take level 1 for the vocabulary; beyond that it is a waste of time. https://www.fishbowlapp.com/post/is-togaf-certification-worth-it (via search snippet)
- Employers want applied experience, not the certificate alone. https://www.dice.com/career-advice/togaf-certification-worth (via search snippet)
- Strong critique from a practitioner with over 10 years in EA: TOGAF has hurt the EA profession and its certificates mainly serve the training industry. https://www.goodreads.com/book/show/40203823-togaf-is-not-an-ea-framework (via search snippet)
- Kotusev calls TOGAF largely symbolic. https://www.bcs.org/articles-opinion-and-research/the-critical-scrutiny-of-togaf/ (search snippet only; page 403)

**ATAM**
- Industry avoids it as heavyweight. https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/
- A NASA-related team called it "heavyweight" and ran a hybrid. https://apps.dtic.mil/sti/pdfs/AD1107054.pdf (via search snippet)
- PBAR was built for agile, production-focused teams. https://www.infoq.com/articles/ieee-pattern-based-architecture-reviews
- The mini-QAW exists to make the QAW "palatable" for agile teams. https://re-magazine.ireb.org/articles/discover-quality-requirements-with-the-mini-qaw

**42010**
- Use it only when compliance requires it. Otherwise use C4, ADRs and Markdown. https://dev.to/adityasatrio/comparing-software-architecture-documentation-models-and-when-to-use-them-495n

---

## 5. Mapping to `pruner`

| Framework concept | Becomes in the skill | Kind |
|---|---|---|
| 42010 stakeholders + concerns | `index.md` role reading paths (role line: "Backend dev: read X, Y") and `concerns:` frontmatter on each page | topic + field |
| 42010 viewpoint | **Page types** (context, containers/building blocks, runtime, deployment, data, cross-cutting, boundary). Each type declares its concerns, audience and notation in the skill's template | template |
| 42010 view | One page instance of a page type | page |
| 42010 view component / legend (2022) | Allows prose/table pages next to diagrams, with a short legend for any diagram | template rule |
| 42010 correspondence | `related:` / `depends_on:` frontmatter links between pages; boundary pages state which other pages they must agree with | field |
| 42010 known inconsistencies | `## Known gaps` section in index; fine-tune review writes drift here | section |
| 42010 decisions + rationale | ADR folder link plus `decisions:` frontmatter that points pages to ADR ids | field |
| 42010 identification/overview | index frontmatter: `entity`, `version`, `last_reviewed`, `scope` | field |
| TOGAF principle template | **Invariant format**: `Name / Statement / Rationale / Implications` (+ `Enforced by:` test or lint, which TOGAF doesn't have) | template |
| TOGAF ABB vs SBB | Optional hint in building-block pages: "capability" line vs "implemented by" line; don't name the acronyms | wording only |
| TOGAF gap analysis (baseline → target) | Fine-tune: "documented vs. code" diff; optional "target" note per page | review step |
| TOGAF Governance Log / compliance review | `review-log.md` (date, scope, findings), appended by fine-tune runs | file |
| ATAM business drivers | Question round 1: "What is the system for, and what must never fail?" → `overview.md` mission | question |
| Utility tree + H/M/L | **Quality goals section**: 3–5 attributes, each with 1–3 scenarios rated (importance, difficulty) | topic |
| Six-part QA scenario | Scenario table columns: source, stimulus, environment, artifact, response, measure (measure required) | template |
| Sensitivity / tradeoff points, risks, non-risks, risk themes | **Fine-tune output** categories | review output |
| Mini-QAW quality web + empathy map | Setup question: "rank these 6 attributes; for absent roles (ops, security, support), guess theirs" | question |
| DCAR traffic lights | Per-decision rating in fine-tune: fits / acceptable / reject | review output |

**Questions per topic, with recommended presets.** The skill asks one question per topic and offers a recommended preset.
- *Roles:* recommended preset is dev, reviewer, ops, new joiner.
- *Quality goals:* recommended preset is the SEI top-5 (modifiability, performance, availability, security, interoperability). https://www.infoq.com/articles/atam-quality-attributes
- *Page types:* recommended preset is a C4-ish set: context, containers, runtime, deployment, cross-cutting.
- *Invariants:* principle format.
- *Decisions:* ADR location.

---

## 6. Keep vs drop

**Name explicitly** (certified architects will recognise these):
- From 42010: *stakeholder*, *concern*, *viewpoint*, *view*, *correspondence*, *architecture decision / rationale*, *entity of interest* (optional).
- From ATAM: *quality attribute scenario* (six parts), *utility tree*, *sensitivity point*, *tradeoff point*, *risk / non-risk*, *risk theme*.
- From TOGAF: *architecture principle* (Name/Statement/Rationale/Implications), *gap analysis*.
- In one line in the skill's README: "Conforms in spirit to ISO/IEC/IEEE 42010 (content, not form)". This is defensible because the standard fixes content, not form, and allows partial ADs. https://noraonline.nl/wiki/ISO_42010

**Use the idea, rename it:**
- ABB/SBB → capability vs "implemented by".
- Governance Log → review log.
- Model kind / legend → "diagram notation" line.
- Mini-QAW web → "rank the qualities".

**Drop as overhead for one software project:**
- TOGAF's Preliminary phase.
- ADM phases E–H as phases.
- The full content metamodel.
- The Enterprise Continuum.
- The Standards Information Base.
- Architecture contracts.
- Maturity and skills frameworks.
- Full B/C/D baselines.
- Formal ADF/ADL conformance cases.
- ATAM Phase 0/3 logistics.
- Evaluation team and stakeholder counts.
- Formal final reports.
- Scenario vote quotas.

Sources: https://dotwork.com/enterprise-architecture/togaf, https://www.codecentric.de/wissens-hub/blog/togaf-in-der-praxistogaf-applied-2, https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/

---

## 7. Fine-tune mode as a "mini-ATAM" in markdown

**Inputs:**
- the existing `docs/architecture/` pages (quality goals with scenarios, invariants, decisions/ADRs, page frontmatter);
- the code (module graph, deps, config, tests);
- the last `review-log.md` entry.

**Steps, each a question round with the user:**
1. Confirm the drivers and mission. Ask whether anything changed since the last review. This is ATAM step 2.
2. Re-rank the quality goals and scenarios on (importance, difficulty). Offer the existing tree as the preset, and propose new scenarios mined from code changes such as a new external dependency or a new queue. This is steps 5 and 7.
3. List the architectural approaches the code actually shows, and diff them against the documented building blocks and invariants. This is step 4 plus gap analysis.
4. For each (H,H) scenario, walk it through the code and docs. Propose sensitivity points, tradeoff points, risks and non-risks, with file references as evidence. The user accepts, edits or rejects each one. This is step 6/8, Lightweight ATAM style.
5. Group the accepted risks into 1–3 risk themes tied to drivers. This is step 9.

**Output:** a dated entry appended to `review-log.md`, and a ranked list of proposed edits applied only after user consent. The entry has five sections:
- *Drift*: docs vs code, file:line;
- *Scenarios*: table with an H/M/L pair per scenario;
- *Sensitivity points*;
- *Tradeoff points*;
- *Risks* (scenario, decision, evidence, mitigation) / *Non-risks*;
- *Risk themes*.

Inconsistencies left open go to `## Known gaps`, the 42010 "known inconsistencies" item.

**Time box:** about 1–2 h of user time, in line with Lightweight ATAM (under 6 h, roughly 15 min per step), PBAR (under 1 h meetings) and the mini-QAW agenda. https://pmc.ncbi.nlm.nih.gov/articles/PMC8838159/, https://www.infoq.com/articles/ieee-pattern-based-architecture-reviews, https://re-magazine.ireb.org/articles/discover-quality-requirements-with-the-mini-qaw
