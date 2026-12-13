
# MHA-CAAS

**Master of Health Administration Competency Assessment and Analytics System**

Current release: 21.1-dev | Research baseline: 20.8  
Browser-native | Windows, Linux, macOS | Chrome and Edge

MHA-CAAS integrates competency-based assessment, mathematical examination design, psychometric analysis, individualized developmental feedback, standard setting, remediation, and continuous quality improvement (CQI) within a freely available, customizable browser application.

Originally developed for the Central Michigan University Master of Health Administration curriculum, the computational framework supports adaptation to other academic disciplines and professional programs. The application requires neither subscription fees, per-student assessment fees, nor a dedicated computational server. Institutions retain control over assessment content, curricular mappings, educational standards, student records, and consequential decisions.

## Purpose

Competency assessment requires more than examination delivery. Programs must establish what students can demonstrate, identify areas requiring development, implement appropriate interventions, and evaluate subsequent improvement. Conventional assessment workflows may fragment these activities across proprietary assessment services, spreadsheets, learning management systems (LMSs), and statistical packages.

MHA-CAAS integrates these activities within an institutionally governed assessment framework. Local execution reduces dependence on external assessment providers, supports faculty-governed content revisions, and keeps assessment records under institutional control. Local processing does not independently establish FERPA compliance or eliminate institutional security, accessibility, validation, and support responsibilities.

## Features

| Component | Capabilities |
|---|---|
| Curriculum management | Editable competencies, program learning outcomes (PLOs), course and student learning outcomes (CLOs/SLOs), curriculum crosswalks, and versioned mappings |
| Item bank | Faculty review, item families, difficulty classifications, anchors, scenario-based items, and calibration governance |
| Examination assembly | Preemptive goal programming (GP) and mixed-integer linear programming (MILP) using HiGHS compiled to WebAssembly |
| Examination delivery | Standalone student HTML, Blackboard TXT, D2L Brightspace CSV, and Canvas Classic Question and Test Interoperability (QTI) exports |
| Individual reports | Observed scores, competency profiles, Wilson confidence intervals, deterministic faculty-editable narratives, and developmental recommendations |
| Longitudinal reports | Matched entry–exit analyses, confidence intervals, paired tests, and standardized effects |
| Program reports | Cohort and competency summaries, privacy suppression, and evidence for program review |
| Classical psychometrics | Item accuracy, corrected item-rest correlations, distractor diagnostics, KR-20, and standard error of measurement |
| Hierarchical psychometrics | Three-parameter logistic (3PL) item response theory (IRT), bounded maximum a posteriori estimation, conditional uncertainty estimates, and calibration review |
| Standard setting | Modified Angoff ratings and faculty-approved attainment rules |
| Remediation | Minimum-credit coverage of confirmed competency deficiencies, with unmapped deficiencies reported separately |
| Multimodal evidence assessment (v21.1-dev) | Faculty-governed evidence matrix, instrument-specific criteria, direct and indirect evidence, attainment screening, and integration with remediation and CQI |
| Continuous quality improvement | Documentation of findings, proposed actions, responsibilities, review status, and follow-up |
| Data management | Department-controlled JSON storage, SHA-256 integrity checks, revision conflict detection, and previous-revision backups |
| Reporting exports | PDF, Excel, and applicable CSV downloads |

## Quick Start

1. Download the faculty application, `MHA_CAAS_v21_1_dev.html`, from the [code branch](https://github.com/dustoff06/MHA_CAAS/tree/code).
2. Open the HTML file in an up-to-date desktop version of Google Chrome or Microsoft Edge on Windows, Linux, or macOS.
3. Connect a new, empty departmental data folder under appropriate institutional access controls. Grant browser access when prompted.
4. Explore the isolated synthetic demonstration dataset before importing operational records.
5. Review the curriculum, item bank, examination blueprint, anchors, and educational decision rules.
6. Construct and review examination forms, archive approved forms, and export the appropriate student assessment packages.
7. Administer assessments, import responses, and review individual, longitudinal, program, and psychometric reports.
8. Apply faculty-approved attainment standards, evaluate confirmed deficiencies, authorize interventions, and document CQI actions.

No Python installation, Node.js installation, dedicated web server, external hosting service, or operating-system-specific installer is required for normal application use. Browser permissions may need to be renewed when reopening the application.

The separate computational research scripts require Python, Node.js, and applicable scientific libraries. Selected supplementary psychometric comparisons also require R and the `mirt` package.

## Assessment Workflow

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

The workflow represents available analytical and educational decision pathways rather than mandatory sequential operations. Descriptive reporting remains available without approved psychometric calibration. Attainment standards, calibration approval, remediation, and curricular interventions require appropriate faculty authorization.

## Mathematical Architecture

### Assessment Assembly

The default MHA configuration uses:

- 200-item examination forms.
- 18 primary competencies derived from the National Center for Healthcare Leadership (NCHL) Health Leadership Competency Model 3.0.
- Six program learning outcomes.
- Secondary American College of Healthcare Executives (ACHE) content coverage goals.
- Twenty designated common anchors for matched entry–exit forms.

Hard constraints enforce examination length, primary competency quotas, item eligibility, anchor inclusion, and applicable item-family restrictions.

Preemptive goal programming sequentially minimizes:

1. Difficulty-distribution deviations.
2. Secondary content coverage deviations.
3. Optional Fisher-information deviations using approved item parameters.
4. Applicable nonanchor item-family overlap.
5. Historical item exposure with seeded tie-breaking.

Previously attained objective values are preserved within specified numerical tolerances. Faculty can therefore express hierarchical assessment priorities without assigning cardinal trade-off weights.

The HiGHS MILP solver executes locally using WebAssembly. Information-enabled examination assembly is available when applicable calibration requirements are satisfied.

### Hierarchical Psychometrics

The unidimensional 3PL model relates correct-response probability to learner proficiency, item discrimination, item difficulty, and a lower asymptote representing pseudo-guessing.

Item difficulties are hierarchically regularized by faculty-approved classification groups. Basic, Intermediate, and Advanced classifications share prior difficulty centers for equivalent difficulty ratings but retain separate group-level offsets. A common standard normal proficiency prior regularizes occasion-specific estimates on a shared reference metric.

Bounded maximum a posteriori (MAP) estimation uses projected limited-memory Broyden–Fletcher–Goldfarb–Shanno (L-BFGS) optimization. Conditional Fisher-information calculations quantify local parameter uncertainty.

Default estimation eligibility requires:

- At least 100 distinct learners.
- At least 50 observed responses per eligible item.
- At least 20 eligible items.
- A connected occasion–item response graph.

Additional calibration approval screens evaluate response counts, conditional uncertainty, corrected item-rest correlations, grouped item fit, parameter boundaries, and stability across successive calibrations.

Estimation eligibility and calibration approval are distinct. Returned parameter estimates do not establish measurement invariance, operational validity, or adequate measurement precision. Conditional uncertainty estimates do not capture full joint posterior uncertainty.

Approved calibrations may inform subsequent examination construction without automatically changing faculty-approved passing standards.

### Educational Decisions

Modified Angoff standard setting translates faculty judgments of minimally acceptable performance into proposed examination passing standards.

Minimum-credit remediation uses binary integer programming to identify the least-credit combination of eligible courses covering confirmed competency deficiencies. Unmapped deficiencies remain subject to faculty review. Optimized curricular coverage does not guarantee subsequent mastery.

The development release supports complementary assessment evidence through a faculty-governed evidence matrix. Evidence is evaluated against approved instrument-specific criteria on its original measurement scale. Direct and indirect evidence remain distinguishable, and missing or conflicting requirements are identified for review.

Automatically generated narratives are deterministic and faculty-editable. Subsequent assessment provides evidence for evaluating remediation effectiveness and informs continuous quality improvement. The application supports professional judgment rather than replacing it.

Complete mathematical formulations, parameter specifications, optimization algorithms, psychometric estimation procedures, and assessment decision rules are provided in [Online Resource 1](https://github.com/dustoff06/MHA_CAAS/tree/supplement).

## Learning Management System Integration

| Delivery route | Format | Description |
|---|---|---|
| Standalone browser | HTML | Local browser execution using the generated student assessment file |
| Blackboard | TXT | Assessment export for compatible Blackboard question-import workflows |
| D2L Brightspace | CSV | Assessment export for compatible Brightspace question-import workflows |
| Canvas Classic | QTI | Assessment export for compatible Canvas Classic question-import workflows |

Question-type compatibility depends on the selected delivery platform, assessment format, and institutional LMS configuration. Situational judgment and open-ended question support may differ across delivery routes.

Verify scoring, item counts, question types, accommodations, timing, response export, and response import within the institutional LMS before consequential use.

LMS-hosted delivery remains dependent on the LMS infrastructure. New examinations use automatically scored items, while historical written-case responses may require faculty rubric scoring. Complementary performance evidence can be incorporated through applicable faculty assessment workflows.

## Customizing for Another Program

MHA-CAAS is designed around institution-editable competency and curriculum specifications rather than a fixed healthcare administration assessment model.

Use **Administration → Curriculum / mapping** to create a draft curriculum, revise competencies, outcomes, and crosswalks, validate mappings, and publish a new curriculum version into an appropriate data folder.

When adapting the application:

1. Define program learning outcomes and applicable professional competencies.
2. Establish course-level learning outcomes and curriculum crosswalks.
3. Review and authorize the assessment item bank.
4. Specify primary competency quotas and secondary content coverage goals.
5. Review item classifications, difficulty targets, anchors, and item families.
6. Establish assessment instruments, rubric criteria, and passing standards.
7. Define eligible remediation courses and competency coverage mappings.
8. Verify reporting and intervention rules before operational deployment.

Preserve historical curriculum specifications, archived examinations, and assessment records. The v20.8 research implementation does not support unrestricted cross-version reporting.

Institutions remain responsible for establishing content validity, assessment suitability, and governance procedures appropriate to their disciplines and student populations.

## Computational Verification

The research evaluation uses a frozen v20.8 implementation for numerical verification and replicated psychometric experiments, with additional evidence-screening and remediation verification conducted using the v21.1 development release.

### Independent Numerical Verification

An isolated synthetic fixture comprising 500 learners, 1,000 examination administrations, and 200,000 item responses was used to evaluate application calculations against independent Python implementations.

The verification included 8,640 numerical comparisons.

| Evaluated quantity | Maximum absolute discrepancy |
|---|---:|
| Tested descriptive reporting statistics | 3.55 × 10⁻¹³ |
| Tested integer counts | 0 |
| Corrected item-rest correlations | 5.11 × 10⁻¹⁵ |
| Penalized hierarchical 3PL objective | 2.03 × 10⁻⁹ |
| Projected gradient norm | 3.36 × 10⁻¹⁴ |
| Conditional item parameter standard deviations | 1.03 × 10⁻¹⁵ |
| Conditional learner proficiency standard errors | 1.12 × 10⁻¹⁶ |
| Independent exit-form optimization objective values | 1.8 × 10⁻¹⁵ |

The psychometric calculations verify numerical agreement at the returned MAP solution rather than independent optimizer convergence or global optimality. Examination assembly verification reproduces the four active exit-form optimization objectives using an independent MILP formulation.

### Replicated Computational Experiments

| Evaluation | Scope |
|---|---|
| Independent numerical verification | 8,640 numerical comparisons |
| Examination assembly | Independent exit-form optimization and mandatory constraint verification |
| Evidence screening | 1,440,000 synthetic competency-level cases |
| Remediation | 100 independently evaluated competency-deficiency patterns |
| Phase I psychometric experiment | 112 conditions, 30 replications per condition, 3,360 datasets |
| Phase II psychometric experiment | 12 conditions, 200 replications per condition, 2,400 datasets |
| Combined psychometric evaluation | 5,760 datasets, 15,880 fitted models, and 1,400 withheld production fits |
| Population-ability and competency-screening experiment | 2,400 population datasets and 4,800 examination-length evaluations |

### Principal Findings

The computational experiments identified several practical considerations for competency-based assessment:

- **Item exposure:** Meeting a minimum cohort-size requirement does not ensure sufficient observations to estimate parameters across an expanded item bank.
- **Growth estimation:** Common prior regularization and differences between estimation and generating scales contribute to growth attenuation.
- **Item-based linking:** Stocking–Lord linking improved mean growth recovery and difficulty interval coverage but increased individual growth error.
- **Examination length:** Longer examinations improved measurement precision, with diminishing returns. Increasing length from 50 to 200 items reduced proficiency RMSE before linking from 0.602 to 0.399 among complete-response conditions with at least 250 learners.
- **Assessment burden:** The 150-item examination achieved approximately 82% of the proficiency RMSE improvement obtained by increasing examination length from 50 to 200 items, although shorter examinations may violate institutional competency-coverage requirements.
- **Competency-score recovery:** Doubling examination length from 90 to 180 items reduced competency-score RMSE by approximately 29%.
- **Classification performance:** Higher passing thresholds increased specificity at the expense of recall. Greater measurement precision did not necessarily improve classification when passing thresholds differed from the reference criterion.

The experiments evaluate numerical fidelity, psychometric operating conditions, measurement precision, and classification trade-offs. They do not establish operational instrument validity, educational effectiveness, or verification of every application function.

All computational experiments use synthetic data. No operational student records are included in the research datasets.

## Reproducibility

Version 20.8 is retained as the frozen research implementation. Version 21.1-dev extends the application through additional development functionality, including multimodal evidence assessment.

The research materials include:

- Frozen application implementation.
- Independent numerical verification procedures.
- Simulation source code and execution instructions.
- Experimental designs and random-seed specifications.
- Psychometric estimation and item-linking algorithms.
- Generating and fitted parameter arrays.
- Replication-level results and statistical summaries.
- Mathematical and computational specifications.

The psychometric experiments execute the frozen application worker through Node.js and use independent Python and selected R implementations for statistical comparisons.

The mathematical supplement documents the optimization formulations, psychometric objective and estimation algorithm, conditional uncertainty calculations, reporting statistics, standard-setting rules, remediation models, and evidence-screening procedures.

See the repository branches and release assets for the associated reproducibility materials.

## Privacy, Security, and Assessment Integrity

MHA-CAAS supports local assessment processing and institution-controlled data storage. These architectural features reduce dependence on external computational services but do not independently ensure regulatory compliance, assessment security, or operational reliability.

Institutional users should observe the following requirements:

- Treat faculty HTML files containing operational question banks or answer keys as confidential. Self-contained HTML files are inspectable and do not provide secure containment of secret content.
- Distribute only the generated student assessment files, subject to institutional examination-security review.
- Store operational assessment data in restricted institutional folders.
- Never commit identifiable student records, confidential item content, operational databases, backups, or private cryptographic keys to a public repository.
- Maintain independent institutional backups. Same-device revision backups do not protect against device loss or disk failure.
- Use a single writing session. Concurrent cross-workstation editing has not been independently certified.
- Recognize that SHA-256 integrity checks detect changes and accidental corruption but do not provide encryption or authentication against malicious payload and digest replacement.
- Verify browser permissions, accessibility, assessment delivery, scoring, and recovery procedures before operational deployment.
- Obtain appropriate institutional privacy, accessibility, content, and assessment approvals.

Synthetic demonstration data should remain isolated from operational calibration, reporting, and consequential educational decisions.

## Repository Organization

### Branches

| Branch | Contents |
|---|---|
| [main](https://github.com/dustoff06/MHA_CAAS/tree/main) | Project documentation and implementation guidance |
| [code](https://github.com/dustoff06/MHA_CAAS/tree/code) | Current browser-native application (`MHA_CAAS_v21_1_dev.html`) |
| [archive](https://github.com/dustoff06/MHA_CAAS/tree/archive) | Historical research implementations, including the frozen v20.8 baseline |
| [supplement](https://github.com/dustoff06/MHA_CAAS/tree/supplement) | Online Resource 1: Mathematical formulations and computational specifications |
| [paper](https://github.com/dustoff06/MHA_CAAS/tree/paper) | Associated research manuscript |

### Release Assets

Research files are distributed through [GitHub Releases](https://github.com/dustoff06/MHA_CAAS/releases).

| Asset | Description |
|---|---|
| `MHA_CAAS_study_runner_v4_1.zip` | Computational study runner, simulation source code, linking algorithms, and execution instructions |
| `psychometric_v41.zip` | Phase I and Phase II psychometric results, fitted parameter arrays, checkpoint databases, and statistical summaries |

Use the frozen research implementation and corresponding experimental files when reproducing manuscript results. Subsequent application development may introduce functionality not evaluated in the original experiments.

## Research and Citation

### Associated Manuscript

Ivanitskaya, L., & Fulton, L. V. (2026). *A closed-loop computational framework for competency-based education: Assessment optimization, hierarchical psychometrics, and continuous quality improvement.* Manuscript in preparation.

Publication metadata will be updated following publication.

### Software Citation

When using MHA-CAAS in research, please identify the application version, repository, and associated manuscript.

Suggested software citation:

Ivanitskaya, L., & Fulton, L. V. (2026). *Master of Health Administration Competency Assessment and Analytics System (MHA-CAAS)* (Version 21.1-dev) [Computer software]. GitHub. https://github.com/dustoff06/MHA_CAAS

For replication of the original numerical verification and psychometric experiments, identify version 20.8 as the frozen research implementation.

### Related Research

Fulton, L., Lieneck, C., Ramamonjiarivelo, Z., Kruse, C. S., & Brooks, M. S. (2021). Competency assessment of an undergraduate program using a third-party, objective pre-post examination. *BMC Medical Education, 21*, 21. https://doi.org/10.1186/s12909-020-02448-z

## License and Availability

MHA-CAAS is freely available without subscription fees or per-student assessment fees.

Public accessibility does not independently establish an open-source license or unrestricted redistribution rights. Applicable copyright and licensing terms govern redistribution. Bundled HiGHS and its JavaScript wrapper retain their respective third-party license notices.

Public demonstration builds should contain only assessment content authorized for public distribution. Operational faculty builds, confidential item banks, and student assessment records must remain separate from the public repository.

Institutions remain responsible for content development, validation, faculty effort, technical support, accessibility, and secure operation.

## Contributions and Issues

Feedback from educators, assessment specialists, psychometricians, operations researchers, and educational technology developers is welcome.

When reporting a defect through [GitHub Issues](https://github.com/dustoff06/MHA_CAAS/issues), include:

- Application version.
- Operating system and version.
- Browser and version.
- Steps to reproduce the issue.
- Expected behavior.
- Observed behavior.
- Relevant error messages or screenshots containing no confidential information.

Use synthetic or appropriately authorized test data. Never attach identifiable student records, confidential assessment content, operational databases, or other restricted institutional materials to public issues.

## Authors

**Lana Ivanitskaya**  
Central Michigan University  
Mount Pleasant, Michigan, USA

**Lawrence V. Fulton**  
Boston College  
Chestnut Hill, Massachusetts, USA

## Acknowledgments

ChatGPT (OpenAI) assisted software development, computational analysis, and manuscript preparation. Claude (Anthropic) assisted methodological and experimental design review.

## Project Philosophy

MHA-CAAS connects assessment construction, measurement, interpretation, intervention, and reassessment within an institutionally governed computational framework. Its purpose is to support transparent, reproducible, and informed educational decisions while preserving faculty authority and institutional control.
