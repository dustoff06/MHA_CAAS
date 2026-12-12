# MHA-CAAS

**Master of Health Administration — Competency Assessment and Analytics System**

Version 21.1-dev | Browser-native | Windows, Linux, macOS | Chrome and Edge

MHA-CAAS integrates competency-based assessment, mathematical examination design, psychometric analysis, individualized developmental feedback, and continuous quality improvement (CQI) in a single, customizable application. Originally developed for the Central Michigan University Master of Health Administration curriculum, its architecture supports adaptation to other academic and professional programs.

The project is intended for free, publicly accessible distribution without a required subscription, per-student assessment fee, or externally hosted computation service. Faculty retain control of assessment content, curricular mappings, standards, and educational decisions.

## Release status

| Version | Purpose |
|---|---|
| `v21.1-dev` | Current development application; adds faculty-governed competency evidence screening and CQI snapshots |
| `v20.8` | Frozen application baseline for reporting, conventional MILP verification and hierarchical psychometric experiments |
| Study runner `v4.1` | Reproducibility harness for the final psychometric refits and item-based linking diagnostics |

The v21.1 development branch retains the v20.8 mathematical worker. The evidence extension has undergone synthetic decision-rule and browser regression checks; this is not a certification of the entire development release for operational use. Use a separate test data folder. Public releases must contain only authorized demonstration content.

## Why MHA-CAAS?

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
| Competency evidence (v21.1-dev) | Faculty-approved direct instrument requirements, separate indirect evidence, missing/conflicting evidence flags, reviewed attainment matrix and CQI snapshots |
| Standard setting | Modified Angoff ratings and faculty-approved decision rules |
| Remediation | Minimum-credit coverage of confirmed competency deficiencies, with unmapped deficiencies reported separately |
| CQI | Documentation of findings, actions, responsibilities and follow-up |
| Data management | Department-controlled JSON storage, SHA-256 integrity checks, revision conflict detection and previous-revision backups |
| Reporting exports | PDF, Excel and applicable CSV downloads |

## Quick start

1. Obtain the authorized v21.1 development HTML from the repository release or institutional distribution location. The research baseline is `MHA_CAAS_v20_8.html`. Do not use a confidential faculty build as a public demonstration file.
2. Open it in an up-to-date desktop version of Google Chrome or Microsoft Edge on Windows, Linux or macOS.
3. Connect a new, empty department data folder under appropriate institutional access controls. Grant browser access when prompted.
4. Explore the isolated synthetic demonstration dataset before importing any operational records.
5. Review the curriculum, item bank, blueprint, anchors and decision rules before constructing operational examinations.
6. Archive approved forms, export the appropriate student assessment package, administer the assessment and import responses for review.

No Python, Node.js, dedicated web server, external hosting or OS-specific installer is required for normal application use. Open the downloaded HTML locally rather than assuming that a GitHub source preview will execute it. Browser permissions may need to be renewed when reopening the application. Python and its scientific libraries are required only for the separate research verification scripts.

## Assessment workflow

```mermaid
flowchart TD
    A[Define competencies and review item bank] --> B[Assemble forms using GP and MILP]
    B --> C{Feasible and faculty approved?}
    C -->|No| A
    C -->|Yes| D[Archive, export and administer]
    D --> E[Validate imported responses and score]
    E --> F[Individual, longitudinal and program reports]
    E --> G[Classical diagnostics and hierarchical 3PL]
    G --> H[Faculty calibration review]
    H -->|Approved parameters| B
    F --> I[Review attainment using approved standards]
    I --> J{Confirmed deficiency?}
    J -->|Yes| K[Optimize and authorize remediation]
    J -->|No| L[Program review and CQI]
    K --> L
    L --> A
```

## Mathematical architecture

### Assessment assembly

The default MHA configuration uses 200-item forms, 18 primary National Center for Healthcare Leadership (NCHL) competencies, six PLOs, secondary American College of Healthcare Executives (ACHE) coverage goals, and 20 common anchors for matched forms. Hard constraints enforce the applicable blueprint, item eligibility and family restrictions. Sequential GP minimizes difficulty-distribution deviations, ACHE coverage deviations, optional Fisher-information deviations, applicable non-anchor family overlap, and historical item exposure with seeded tie-breaking. Previously attained objective values are preserved within numerical tolerances.

MILP is selected because examination assembly requires discrete item-selection decisions under explicit linear content and operational constraints. Preemptive GP is selected because faculty priorities are assumed to be hierarchical rather than compensatory: faculty can rank objectives without eliciting cardinal trade-off weights across unlike units. This is a governance choice, not a claim of superiority over weighted GP. Information-enabled assembly is an optional capability, not an empirically demonstrated improvement in form comparability.

### Hierarchical psychometrics

The 3PL model estimates the probability of a correct response using learner proficiency, item discrimination, item difficulty and a lower asymptote. Item difficulty is hierarchically regularized by classification group. Bounded maximum a posteriori (MAP) estimation uses projected limited-memory Broyden–Fletcher–Goldfarb–Shanno (L-BFGS) optimization. Conditional Fisher-information calculations quantify local parameter uncertainty. Approved calibrations may inform subsequent form construction; they do not automatically change approved passing standards.

### Educational decisions

Modified Angoff standard setting and minimum-credit remediation connect assessment evidence to faculty-authorized decisions. Automatically generated narratives are deterministic, not generated by a large language model. The application supports professional judgment rather than replacing it. In v21.1-dev, faculty select required direct instruments, review evidence in its original scale, resolve missing or conflicting records, and authorize decisions. Indirect evidence is retained separately; no automatic cross-scale averaging or graduation decision is performed. The evidence module does not automatically import examination scores or alter existing passing rules.

## Learning management system integration

| Delivery route | Format | Notes |
|---|---|---|
| Standalone | HTML | Local browser execution; distribute only the generated student file |
| Blackboard | TXT | SJT export restricted |
| D2L Brightspace | CSV | Supports single-best-response situational judgment test (SJT) items |
| Canvas Classic | QTI | SJT export restricted |

Verify scoring, item counts, accommodations, timing, response export and import in your institution's LMS before high-stakes use. LMS-hosted delivery remains dependent on the LMS infrastructure. New assessments are auto-scored; historical written-case responses may require faculty rubric scoring.

## Customizing for another program

Use **Administration → Curriculum / mapping** to create a draft curriculum, revise competencies, outcomes and crosswalks, validate mappings and publish a new curriculum version into an empty data folder. Revisit item classifications, quotas, anchors, rubrics and remediation mappings after changes. Preserve the original data folder for historical records. Cross-version reporting is not supported in the evaluated v20.8 baseline; do not assume cross-version compatibility without testing.

## Computational verification

The v20.8 numerical verification uses an isolated synthetic fixture comprising 500 learners, 1,000 administrations and 200,000 item responses. Independent Python calculations were compared with the browser application outputs.

| Evaluated quantity | Maximum absolute discrepancy |
|---|---:|
| Tested descriptive reporting statistics | 3.55 × 10⁻¹³ |
| Tested integer counts | 0 |
| Corrected item-rest correlations | 5.11 × 10⁻¹⁵ |
| Penalized hierarchical 3PL objective | 2.03 × 10⁻⁹ |
| Projected gradient norm | 3.36 × 10⁻¹⁴ |
| Conditional item parameter standard deviations | 1.03 × 10⁻¹⁵ |
| Conditional learner proficiency standard errors | 1.12 × 10⁻¹⁶ |

Independent MILP reproduction of the four active conventional exit-form objective values agreed within 1.8 × 10⁻¹⁵ on the evaluated fixture. The v21.1 evidence rules agreed with independent Python logic on 1,440,000 synthetic competency-level comparisons; independent enumeration reproduced the minimum-credit remediation solution and unmapped deficiencies in 100 sampled patterns.

These are checks of specified calculations and decision logic, not evidence of educational effectiveness, instrument validity, global 3PL optimality or verification of every function.

## Research evaluation

The current manuscript addresses three questions:

1. To what extent does MHA-CAAS reproduce independently derived mathematical and statistical reference solutions across its reporting, optimization, psychometric, evidence-screening, and remediation functions?
2. Under what conditions of cohort size, item-pool size, examination length, and omission mechanism does the hierarchical 3PL estimator implemented in MHA-CAAS recover item parameters, individual proficiency, and latent growth, and how well do its conditional uncertainty intervals cover generating parameters?
3. How do underlying student ability, examination length, and faculty-defined passing thresholds affect competency-score recovery and examination-based classification performance within the MHA-CAAS assessment framework?

### Hierarchical psychometric experiment

The two-phase experiment comprises 5,760 synthetic datasets (3,360 screening and 2,400 confirmatory), 17,280 primary-estimator attempts, 15,880 returned fits and 1,400 expected production screening refusals. Four Phase II conditions are deterministic learner-gate refusals; eight provide informative recovery confirmation. The v4.1 runner preserves the frozen production worker and original seeded design, refits the three primary estimators, and saves generating and estimated parameter arrays. Original external sentinel fits were retained rather than repeated.

Native-scale results remain relevant to the implemented estimator. Stocking–Lord and mean–sigma oracle item linking distinguish latent metric discrepancies from residual estimation error. Phase I production difficulty coverage after Stocking–Lord linking ranged from 95.48% to 96.71% across cohort sizes, compared with native coverage of 34.17%–76.81%. Residual log-discrimination undercoverage remains. Linked intervals treat the linking coefficients as fixed; operational use cannot assume known generating item parameters. Linking improves population mean growth recovery in the evaluated conditions but can increase individual growth error. Sparse item exposure remains a limitation.

### Competency-score recovery and screening

A separate experiment uses 600 matched base datasets, four population mean expected-score targets (50%, 60%, 70%, 80%) and nested 90- and 180-item forms, giving 2,400 population-level datasets and 4,800 population-by-length evaluations. Doubling items per competency reduced score RMSE by approximately 29%, consistent with the expected inverse-square-root sampling-error relationship. Classification trade-offs depend on ability and passing thresholds relative to a fixed 60% synthetic reference criterion. That criterion is not an empirically established educational standard. This experiment evaluates observed scores, not fitted proficiency or the accuracy of faculty and self-assessment modalities.

## Reproducing the research

Keep application versions and study versions separate. The following are recommended release assets (upload them or provide archival links before advertising availability):

| Asset | Purpose |
|---|---|
| `MHA_CAAS_v20_8.html` | Exact frozen application baseline, if approved for public release |
| `MHA_CAAS_study_runner_v4_1.zip` | Psychometric code, frozen worker and tests; subject to the same content-release review |
| `MHA_CAAS_population_ability.zip` | Examination-screening code and results |
| `psychometric_v41.zip` | Completed psychometric results, checkpoint and fitted parameter archives; suitable for an archival release asset rather than ordinary Git tracking |
| `MHA_CAAS_v17.zip` | Current manuscript and figures, subject to author and journal release arrangements |

From the extracted psychometric runner directory (Python 3.10+, Node.js 18+):

```bash
python -m pip install -r requirements.txt
python test_linking.py
python -u study.py --html MHA_CAAS_v20_8.html --phase 1 --workers 7 --out psychometric_v41
python -u study.py --html MHA_CAAS_v20_8.html --phase 2 --workers 7 --out psychometric_v41
```

From the extracted population-ability directory (Python, NumPy, pandas and SciPy):

```bash
python -u classify_ability.py --reps 30 --workers 4 --criterion .60 --out results_ability
```

The earlier weighted and replicated information-enabled GP comparisons are exploratory engineering work outside the final manuscript evaluation; the latter was discontinued after narrowing the research scope. The optional GP runner is not required to reproduce the final research findings. Preserve historical artifacts separately and do not represent incomplete comparisons as confirmatory results.

Frozen source SHA-256 (original research files, not sanitized derivatives):

```text
v20.8     879783d4a0c03014e86eb7b75435e069ae179af2f18171f359afa9299cf1b899
v21.1-dev 73bf0c491f546c06a3aff9cd0f47a1ef7d8da81db6d28c1577a8000386223907
```

## Privacy, security and assessment integrity

- Treat the faculty HTML application as confidential whenever it contains operational question banks or answer keys. A self-contained HTML file is inspectable; it is not a secure container for secret content.
- Distribute generated student assessments only, subject to institutional examination-security review.
- Store operational data in a restricted institutional folder. Do not commit student records, confidential item content, operational databases, backups or private cryptographic keys to a public repository.
- Maintain independent institutional backups. Same-device revision backups do not protect against device loss or disk failure.
- Use a single writing session. Concurrent cross-workstation editing is not certified.
- SHA-256 integrity checks detect changes but do not provide encryption or authentication against a malicious writer.
- Obtain institutional privacy, accessibility, content and assessment approvals before operational deployment.

## Research and citation

Ivanitskaya, L., & Fulton, L. V. (in preparation). *A Closed-Loop Computational Framework for Competency-Based Education: Assessment Optimization, Hierarchical Psychometrics, and Continuous Quality Improvement.*

Related foundational work:

Fulton, L., Lieneck, C., Ramamonjiarivelo, Z., Kruse, C. S., & Brooks, M. S. (2021). Competency assessment of an undergraduate program using a third-party, objective pre-post examination. *BMC Medical Education, 21*, 21. https://doi.org/10.1186/s12909-020-02448-z

Please cite the software version and associated manuscript when using MHA-CAAS in research. Publication metadata and software archival DOI are pending.

## License and availability

The intended distribution model is free and publicly accessible. The project license and public release arrangements must be confirmed by the copyright holder before redistribution. Public availability alone does not establish an open-source license. Bundled HiGHS and its JavaScript wrapper retain their applicable third-party license notices.

Before public release, prepare a sanitized demonstration build containing only content authorized for public distribution. Keep operational faculty builds and assessment data separate.

## Contributions and issues

Feedback from educators, assessment specialists, psychometricians and operations researchers is welcome. When reporting a defect, include the application version, operating system, browser version, steps to reproduce, expected result and observed result. Use synthetic or properly authorized test data; never attach confidential assessment materials or identifiable student records to public issues.
