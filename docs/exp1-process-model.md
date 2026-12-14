# Experiment 1: Analysis and Identification of a Suitable Process Model

| Item | Details |
|---|---|
| Course | BCSE301P Software Engineering Lab |
| Faculty | Prof Anil Kumar K, SCOPE, VIT Vellore |
| Student | K Theja Reddy (24BCE0952) |
| Project | MediTrack: Hospital Medicine Dispensing and Expiry Audit System |
| Experiment | 1 of 10 |
| Date | 14 December 2026 |
| Repository tag | `exp1-final` |

**Aim.** To analyse the characteristics of the MediTrack project and select, with written justification, the most suitable software process model.

**Tools used.** Microsoft Word (report), Microsoft Excel / LibreOffice Calc (decision matrix, `exp1-decision-matrix.xlsx`), Git and GitHub (repository, tag), GitHub Projects (team board).

---

## 1. Project title, team members and roles

**Project:** MediTrack: Hospital Medicine Dispensing and Expiry Audit System (self-proposed project, outside the published list; subject to faculty approval in Lab 1).

This is an individual project, so all four roles are held by one person.

| Member | Registration no. | Roles |
|---|---|---|
| K Theja Reddy | 24BCE0952 | Product owner, Architect, Quality lead, Scrum master / repository owner |

## 2. Project description

MediTrack is a web system for a hospital pharmacy that controls how medicines move from the pharmacy store to the patient's bedside. Doctors raise electronic prescriptions; the pharmacist verifies each prescription and dispenses it batch by batch, always issuing the earliest-expiring stock first; ward nurses confirm administration to the patient by scanning the batch barcode; and an internal auditor reviews stock, expiry and controlled-drug registers. The system checks every batch against an external drug-regulator database to block recalled or banned medicines, raises alerts for stock that expires within 30 days, and keeps a tamper-evident audit trail of every action. The main features are e-prescription, verified dispensing, FEFO (first-expiry-first-out) stock control, expiry and recall alerts, bedside administration record, and audit reports.

| Actor | What they do in MediTrack |
|---|---|
| Doctor | Raises and cancels electronic prescriptions |
| Pharmacist | Verifies prescriptions, dispenses batches, receives stock, writes off expired stock |
| Ward nurse | Receives medicines for the ward, records administration to the patient |
| Internal auditor | Reviews audit trail, expiry reports and controlled-drug register |
| Administrator | Manages users, roles, wards and drug master data |
| Drug-regulator database (external system) | Supplies recall and ban notices for drug batches |

**Feature that adds design depth:** FEFO batch allocation combined with automatic blocking of recalled batches, with every dispensing decision traceable from prescription to patient.

## 3. Project characteristics

| Factor | Rating (1–5) | Reason |
|---|---|---|
| Requirement clarity | 4 | Dispensing rules come from pharmacy practice and drug regulations, so they are well defined before design starts. |
| Expected requirement change | 2 | Regulations change slowly; only report layouts and screens are likely to change. |
| Technical risk | 4 | A dispensing error or a missed recall can harm a patient, so correctness risk is high. |
| Need for early delivery | 2 | A partially working dispensing system cannot be used safely; the hospital needs a complete, verified release. |
| Availability of users for feedback | 3 | Pharmacists and nurses can review screens at set points, but not continuously during shifts. |
| Need for formal documentation / compliance | 5 | Drug-control audits require documented requirements, test evidence and an audit trail. |

## 4. Models considered

| Model | Short description |
|---|---|
| Waterfall | Phases run once in sequence: requirements, design, code, test, deploy. Simple and well documented, but testing comes late. |
| V-Model | Waterfall with a matching test level for every development phase (requirements ↔ acceptance test, system design ↔ system test, architecture ↔ integration test, module design ↔ unit test). Gives full traceability. |
| Incremental | The system is delivered in planned increments, each adding features on top of a planned core. |
| Prototyping | A quick prototype is built to clarify unclear requirements, especially the user interface, then thrown away or evolved. |
| Spiral | Repeated cycles of planning, risk analysis, engineering and evaluation; strong on risk but heavy for small projects. |
| Scrum (Agile) | Fixed-length sprints deliver working increments from a product backlog, with daily stand-ups, review and retrospective. |

## 5. Weighted decision matrix

Scores are from 1 (poor fit) to 5 (excellent fit) for MediTrack specifically. Weights add up to 100. The calculation is in `docs/exp1-decision-matrix.xlsx`.

| Criterion | Weight | Waterfall | V-Model | Incremental | Prototyping | Spiral | Scrum |
|---|---|---|---|---|---|---|---|
| Verification and traceability of safety requirements | 25 | 3 | 5 | 3 | 1 | 4 | 2 |
| Fits stable, regulation-defined requirements | 20 | 5 | 5 | 4 | 2 | 3 | 2 |
| Risk control (patient safety) | 20 | 2 | 4 | 3 | 2 | 5 | 3 |
| Formal documentation and audit compliance | 15 | 5 | 5 | 3 | 1 | 4 | 2 |
| Fits a one-person student project | 10 | 4 | 4 | 4 | 4 | 1 | 2 |
| Early working release and user feedback | 10 | 1 | 1 | 4 | 5 | 3 | 5 |
| **Weighted score (out of 5)** | **100** | **3.40** | **4.30** | **3.40** | **2.10** | **3.60** | **2.50** |

**Calculation.** Weighted score = Σ (weight × score) ÷ 100. For example, V-Model = (25×5 + 20×5 + 20×4 + 15×5 + 10×4 + 10×1) ÷ 100 = (125 + 100 + 80 + 75 + 40 + 10) ÷ 100 = **4.30**. Spiral = (100 + 60 + 100 + 60 + 10 + 30) ÷ 100 = 3.60. Scrum = (50 + 40 + 60 + 30 + 20 + 50) ÷ 100 = 2.50.

## 6. Selected model and justification

**Decision: V-Model**, with a short user-interface prototype inside the requirements phase. It scores 4.30, clearly ahead of Spiral (3.60) and well ahead of Scrum (2.50).

1. **Traceability is a patient-safety need.** Every rule (FEFO allocation, recall blocking, controlled-drug logging) must be proved by a test. The V-Model pairs each requirement and design level with a planned test level, so nothing is left unverified.
2. **Requirements are stable and known up front.** Dispensing rules come from regulations, not from user experimentation, so Scrum's main strength (absorbing change) adds little, while its weak documentation would hurt.
3. **Audit and compliance need formal documents.** The V-Model naturally produces the requirement specification, design documents and test evidence that a drug-control audit asks for; these also map directly onto Experiments 2–10.
4. **It suits a one-person project.** Scrum needs a separate product owner, Scrum master and team for its ceremonies, and Spiral needs dedicated risk-analysis effort each cycle; the V-Model's phase-by-phase plan is manageable for one student.

**Why not Spiral?** Spiral is strongest on risk, but repeated full cycles are too heavy for one person in one semester. Its key idea, early risk analysis, is kept in the tailoring below.

## 7. Tailoring

| Item | Plan |
|---|---|
| Phase length | One lab week per phase; each experiment is one phase or one design level. |
| Prototype step | A clickable paper/draw.io prototype of the dispensing and nurse-administration screens during the requirements phase, reviewed with a pharmacist or nurse and then discarded. |
| Reviews ("ceremonies") | A phase-gate review at the end of every phase using a checklist; a short weekly self-review recorded on the GitHub Projects board; risk review at each gate. |
| Board | GitHub Projects with columns Backlog, Sprint, In progress, Review, Done; each experiment is one card group. |

**Artefacts for Experiments 2–10 mapped to the V-Model:**

| V-Model level (left side) | Experiment artefact | Matching test level (right side) |
|---|---|---|
| Project planning | Exp 2: WBS and Gantt chart (ProjectLibre) | — |
| Requirements analysis | Exp 6: use-case model; requirement specification | Acceptance test plan (Exp 9) |
| System design | Exp 3: ER diagram and schema; Exp 4: DFDs and data dictionary | System test cases (Exp 9) |
| Architectural design | Exp 8: architecture / component and deployment diagrams | Integration test cases (Exp 9) |
| Module design | Exp 5: state and activity diagrams; Exp 6: class diagram; Exp 7: sequence diagrams | Unit tests in JUnit (Exp 9) |
| Implementation / UI | Exp 10: user-interface design | Selenium UI tests (Exp 9) |

A **requirements traceability matrix** (requirement ID → design element → test case) is updated at every phase gate.

**Tools:** Modelio and draw.io (models), ProjectLibre (plan), MySQL Workbench (ERD), JUnit, Selenium and JMeter (tests), Git and GitHub (versioning, board, tags).

## 8. Risks of the chosen model and how they will be reduced

| Risk | Mitigation |
|---|---|
| Users see the system late and the UI may not suit ward staff | Throw-away UI prototype reviewed during the requirements phase |
| A requirement change is expensive once design is under way | Change requests logged on the board; impact checked through the traceability matrix before acceptance |
| Defects found late in testing | Test cases written on the right side of the V as soon as each left-side document is done, not after coding |
| Heavy documentation for one person | Use templates; keep each document limited to what the next experiment needs |
| Regulator database unavailable or changed | Isolate it behind an interface; use a mock service for testing |

## Result

The MediTrack project was analysed on six factors and six process models were compared using a weighted decision matrix. The V-Model scored highest (4.30 out of 5) and was selected, tailored with a short UI prototype and phase-gate reviews, and mapped onto the artefacts of Experiments 2–10.

## Repository link and tag

- Repository: https://github.com/thejareddyk2024-cmd/KThejaReddySoftwareEngineering24BCE0952
- Tag: `exp1-final`

## References and evidence

1. **BCSE301P Lab Manual, Experiment 1: Analysis and identification of suitable process models (Prof Anil Kumar K, VIT, 9 Dec 2026)**: Aim, tools, procedure steps 1–9, six project factors, weighted-score formula, report template, record format, repository layout, tag naming and board columns. Course handout distributed by the faculty (not public).
2. **Wikipedia – V-model (software development)**: V-Model as an extension of Waterfall in which every verification-phase stage has a matching validation (test) stage (Sections 3, 4.4, 4.7). <https://en.wikipedia.org/wiki/V-model_(software_development)>
3. **Qt – The V-Model in Software Testing**: V-Model pairs each development phase with its own test activity; development on the left branch, testing on the right (Sections 3, 4.7). <https://www.qt.io/quality-assurance/blog/the-v-model-in-software-testing>
4. **Carnegie Mellon SEI – Using V Models for Testing (D. Firesmith)**: V model links early development activities to their corresponding verification and validation activities (Section 4.6, reason 1). <https://sei.cmu.edu/blog/using-v-models-for-testing>
5. **Software Traceability for Medical Device Software (Springer book chapter)**: Because of traceability requirements, most medical-device software companies adopt the V-model (Section 4.6, reasons 1 and 3). <https://doi.org/10.1007/978-1-4471-2239-5_15>
6. **IEC 62304:2006 Medical device software – Software life cycle processes (preview)**: Standard for medical-device software life cycles; includes "Software as part of the V-model" (Annex C) (Section 4.6). <https://webstore.iec.ch/preview/info_iec62304%7bed1.0%7den_d.pdf>
7. **W. W. Royce – Managing the Development of Large Software Systems (IEEE WESCON, 1970)**: Origin of the sequential (Waterfall) model (Sections 3, 4.4). <https://faculty.washington.edu/hazeline/misc/reserve/royce_waterfall.pdf>
8. **B. W. Boehm – A Spiral Model of Software Development and Enhancement (IEEE Computer, 1988)**: Spiral model as a risk-driven approach with repeated cycles (Sections 3, 4.4, 4.6 "Why not Spiral"). <https://faculty.washington.edu/hazeline/misc/reserve/boehm_spiralmodel.pdf>
9. **K. Schwaber and J. Sutherland – The 2020 Scrum Guide**: Scrum team accountabilities, sprints and events used to compare Scrum (Sections 4.4, 4.6 reason 4). <https://www.scrumguides.org/scrum-guide.html>
10. **ASQ – What is a Decision Matrix?**: Weighted decision matrix method: set weighted criteria, then evaluate each option against them (Sections 3, 4.5). <https://asq.org/quality-resources/decision-matrix>
11. **WHO TRS 908, Annex 9 – Guide to Good Storage Practices for Pharmaceuticals**: First-expired/first-out (FEFO) stock rotation principle used by MediTrack (Section 4.2). <https://www.bsigroup.com/globalassets/localfiles/en-th/gdp-gsdp/who-trs908-annex9-guidegoodstoragepractices.pdf>
12. **CDSCO – Guidelines on Recall and Rapid Alert System for Drugs (2024)**: Drug recalls directed by regulators, the basis for MediTrack's recall-blocking feature and external regulator system (Section 4.2). <https://cdsco.gov.in/opencms/export/sites/CDSCO_WEB/Pdf-documents/biologicals/Guidelinerapid24.pdf>
13. **CDSCO – Latest Alerts (monthly Not-of-Standard-Quality drug lists)**: Regulator publishes batch-level drug alerts that MediTrack checks each batch against (Section 4.2). <https://cdsco.gov.in/opencms/opencms/en/Latest-Alerts>
14. **GitHub Docs – Managing releases in a repository**: Creating the exp1-final tag through a release (Section 5, step 9). <https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository>
15. **GitHub Docs – About Projects**: GitHub Projects board used as the team board (Sections 4.7, 5). <https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects>

## AI-use declaration

An AI assistant was used to help draft this report's structure and wording and to suggest initial scores for the decision matrix. I reviewed every factor rating, weight and score, checked the weighted-score calculation myself, and can explain each choice in the viva.

What I changed after review: _[K Theja Reddy to fill in before submission]_
