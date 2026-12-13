# MHA-CAAS

**Master of Health Administration — Competency Assessment and Analytics System**

Version 20.8 | Browser-native | Windows, Linux, macOS | Chrome and Edge

MHA-CAAS integrates competency-based assessment, mathematical examination design, psychometric analysis, individualized developmental feedback, and continuous quality improvement (CQI) in a single, customizable application. Originally developed for the Central Michigan University Master of Health Administration curriculum, its architecture supports adaptation to other academic and professional programs.

The project is intended for free, publicly accessible distribution without a required subscription, per-student assessment fee, or externally hosted computation service. Faculty retain control of assessment content, curricular mappings, standards, and educational decisions.

## Purpose

Competency assessment is more than examination delivery. Programs must determine what students can demonstrate, identify areas requiring development, and translate assessment evidence into curricular improvement. Conventional workflows can fragment these activities across proprietary assessment services, spreadsheets, learning management systems, and statistical packages.

MHA-CAAS connects these activities while reducing dependence on external assessment providers, allowing locally governed content revisions, and keeping assessment records under institutional control. Local execution does not, by itself, establish FERPA compliance or eliminate institutional security and support responsibilities.

## Features

| Component | Capabilities |
|---|---|
| Curriculum management | Editable competencies, program learning outcomes (PLOs), course/student learning outcomes (CLOs/SLOs), curriculum crosswalks and versioned mappings |
| Item bank | Faculty review, item families, difficulty classifications, anchors, scenario-based items and calibration governance |
| Examination assembly | Preemptive goal programming (GP) and mixed-integer linear programming (MILP) using HiGHS WebAssembly |
| Examination delivery | Standalone student HTML, Blackboard TXT, D2L Brightspace CSV and Canvas Classic Question and Test Interoperability (QTI) exports |
| Individual reports | Observed scores, competency profiles, Wilson confidence intervals, automatically generated faculty-editable narratives and developmental recommendations |
| Longitudinal reports | Matched entry–exit analyses, confidence intervals, paired tests and standardized effects |
| Program reports | Cohort and competency summaries, privacy suppression and evidence for program review |
| Psychometrics | Item accuracy, corrected item-rest correlations, distractor diagnostics, KR-20, standard error of measurement, hierarchical three-parameter logistic (3PL) item response modeling |
| Standard setting | Modified Angoff ratings and faculty-approved decision rules |
| Remediation | Minimum-credit coverage of confirmed competency deficiencies, with unmapped deficiencies reported separately |
| CQI | Documentation of findings, actions, responsibilities and follow-up |
| Data management | Department-controlled JSON storage, SHA-256 integrity checks, revision conflict detection and previous-revision backups |
| Reporting exports | PDF, Excel and applicable CSV downloads |

## Quick start

1. Obtain the faculty application HTML file (`MHA_CAAS_v21_1_dev.html`) from the authorized distribution location.
2. Open it in an up-to-date desktop version of Google Chrome or Microsoft Edge on Windows, Linux or macOS.
3. Connect a new, empty department data folder under appropriate institutional access controls. Grant browser access when prompted.
4. Explore the isolated synthetic demonstration dataset before importing any operational records.
5. Review the curriculum, item bank, blueprint, anchors and decision rules before constructing operational examinations.
6. Archive approved forms, export the appropriate student assessment package, administer the assessment and import responses for review.

No Python, Node.js, dedicated web server, external hosting or OS-specific installer is required for normal application use. Browser permissions may need to be renewed when reopening the application. Python and its scientific libraries are required only for the separate research verification scripts.

## Assessment workflow

```mermaid
---
config:
  flowchart:
    nodeSpacing: 45
    rankSpacing: 50
    padding: 20
---
flowchart TD
    A["Define competencies<br/>Review item bank"] --> B["Assemble forms<br/>Preemptive GP and MILP"]
    B --> C{"Feasible and<br/>faculty approved?"}
    C -->|No| A
    C -->|Yes| D["Archive, export<br/>and administer"]
    D --> E["Validate responses<br/>and score assessments"]
    E --> F["Individual, longitudinal<br/>and program reports"]
    E --> G["Classical diagnostics<br/>Hierarchical 3PL"]
    G --> H["Faculty review<br/>of calibration"]
    H -->|Approved parameters| B
    F --> I["Review attainment<br/>using approved standards"]
    I --> J{"Confirmed<br/>deficiency?"}
    J -->|Yes| K["Optimize and<br/>authorize remediation"]
    J -->|No| L["Program review<br/>and CQI"]
    K --> L
    L --> A
```

## Mathematical architecture

### Assessment assembly

The default MHA configuration uses 200-item forms, 18 primary National Center for Healthcare Leadership (NCHL) competencies, six PLOs, secondary American College of Healthcare Executives (ACHE) coverage goals, and 20 common anchors for matched forms. Hard constraints enforce the applicable blueprint, item eligibility and family restrictions. Pre-emptive Goal Programming minimizes difficulty-distribution deviations, ACHE coverage deviations, optional Fisher-information deviations, applicable non-anchor family overlap, and historical item exposure with seeded tie-breaking. Previously attained objective values are preserved within numerical tolerances.

### Hierarchical psychometrics

The 3PL model estimates the probability of a correct response using learner proficiency, item discrimination, item difficulty and a lower asymptote. Item difficulty is hierarchically regularized by classification group. Bounded maximum a posteriori (MAP) estimation uses projected limited-memory Broyden–Fletcher–Goldfarb–Shanno (L-BFGS) optimization. Conditional Fisher-information calculations quantify local parameter uncertainty. Approved calibrations may inform subsequent form construction; they do not automatically change approved passing standards.

### Educational decisions

Modified Angoff standard setting and minimum-credit remediation connect assessment evidence to faculty-authorized decisions. Modified Angoff standard setting translates faculty judgments of minimally acceptable performance into proposed examination passing standards. Following faculty confirmation of competency deficiencies, minimum-credit remediation uses binary integer programming to identify the least-credit combination of eligible courses covering the identified deficiencies. Subsequent assessment provides evidence of remediation effectiveness, completing the continuous quality improvement cycle.Automatically generated narratives are deterministic. The application supports professional judgment rather than replacing it.

## Learning management system integration

| Delivery route | Format | Notes |
|---|---|---|
| Standalone | HTML | Local browser execution; distribute only the generated student file |
| Blackboard | TXT | Supports Multiple Choice (MC) and Open-Ended Questions.  BB import of situational judgment test (SJT) items is not yet supported. |
| D2L Brightspace | CSV | Supports MC, SJT, Open-Ended |
| Canvas Classic | QTI | Supports MC, Open-Ended Questions.  Canvas import of SJT items is not yet supported. |

Verify scoring, item counts, accommodations, timing, response export and import in your institution's LMS before high-stakes use. LMS-hosted delivery remains dependent on the LMS infrastructure. New assessments are auto-scored; historical written-case responses may require faculty rubric scoring.

## Customizing for another program

Use **Administration → Curriculum / mapping** to create a draft curriculum, revise competencies, outcomes and crosswalks, validate mappings and publish a new curriculum version into an empty data folder. Revisit item classifications, quotas, anchors, rubrics and remediation mappings after changes. Preserve the original data folder for historical records. Cross-version reporting is not supported in v20.8.

## Computational verification

The research evaluation uses an isolated synthetic fixture comprising 500 learners, 1,000 administrations and 200,000 item responses. Independent Python calculations were compared with the browser application outputs.

| Evaluated quantity | Maximum absolute discrepancy |
|---|---:|
| Tested descriptive reporting statistics | 3.56 × 10⁻¹³ |
| Tested integer counts | 0 |
| Corrected item-rest correlations | 5.11 × 10⁻¹⁵ |
| Penalized hierarchical 3PL objective | 2.03 × 10⁻⁹ |
| Projected gradient norm | 3.36 × 10⁻¹⁴ |
| Conditional item parameter standard deviations | 1.03 × 10⁻¹⁵ |
| Conditional learner proficiency standard errors | 1.12 × 10⁻¹⁶ |

These results establish numerical agreement for the tested calculations. They do not establish educational effectiveness, instrument validity, global 3PL optimality, independent MILP solution optimality, or verification of every application function. The synthetic fixture is a software test dataset, not evidence of student learning gains.

The manuscript and supporting verification materials document the mathematical formulations, numerical assumptions and remaining evaluation requirements.

## Privacy, security and assessment integrity

- Treat the faculty HTML application as confidential whenever it contains operational question banks or answer keys. A self-contained HTML file is inspectable; it is not a secure container for secret content.
- Distribute generated student assessments only, subject to institutional examination-security review.
- Store operational data in a restricted institutional folder. Do not commit student records, confidential item content, operational databases, backups or private cryptographic keys to a public repository.
- Maintain independent institutional backups. Same-device revision backups do not protect against device loss or disk failure.
- Use a single writing session. Concurrent cross-workstation editing is not certified.
- SHA-256 integrity checks detect changes but do not provide encryption or authentication against a malicious writer.
- Obtain institutional privacy, accessibility, content, and assessment approvals before operational deployment.

## Structure

## Repository Organization

```text
MHA-CAAS
│
├── main                           Documentation
│   └── README.md
│
├── code                           Current application
│   └── MHA_CAAS_v21_1_dev.html
│
├── archive                        Historical research baseline
│   └── MHA_CAAS_v20_8.html
|
├── supplement                     Online resource for paper
│   └── MHA_CAAS_v20_8.html
│
└── Releases
    └── v21.1-dev
        ├── MHA_CAAS_study_runner_v4_1.zip
        └── psychometric_v41.zip
```

### Branches

- **main:** Project documentation and implementation guidance.
- **code:** Current browser-native application.
- **archive:** Historical application versions retained for research reproducibility.

### Release Assets

- **Study Runner v4.1:** Simulation source code, linking algorithms, frozen application, and execution instructions.
- **Psychometric Results v4.1:** Complete Phase I and Phase II results, fitted parameter arrays, checkpoint databases, and statistical summaries.

## Research and citation

Ivanitskaya, L. & Fulton, L. V., et al. (in preparation). *A Closed-Loop Computational Framework for Competency-Based Education: Assessment Optimization, Hierarchical Psychometrics, and Continuous Quality Improvement.*

Related foundational work:

Fulton, L., Lieneck, C., Ramamonjiarivelo, Z., Kruse, C. S., & Brooks, M. S. (2021). Competency assessment of an undergraduate program using a third-party, objective pre-post examination. *BMC Medical Education, 21*, 21. https://doi.org/10.1186/s12909-020-02448-z

Please cite the software version and associated manuscript when using MHA-CAAS in research. Final author list, publication metadata and software archival DOI are pending.

## License and availability

The intended distribution model is free and publicly accessible. The project license and public release arrangements must be confirmed by the copyright holder before redistribution. Public availability alone does not establish an open-source license. Bundled HiGHS and its JavaScript wrapper retain their applicable third-party license notices.

Before public release, prepare a sanitized demonstration build containing only content authorized for public distribution. Keep operational faculty builds and assessment data separate.

## Contributions and issues

Feedback from educators, assessment specialists, psychometricians and operations researchers is welcome. When reporting a defect, include the application version, operating system, browser version, steps to reproduce, expected result and observed result. Use synthetic or properly authorized test data; never attach confidential assessment materials or identifiable student records to public issues.
