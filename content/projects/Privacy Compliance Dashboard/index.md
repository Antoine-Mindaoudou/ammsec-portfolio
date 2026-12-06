---
title: Privacy Compliance Dashboard
date: 2026-09-11
summary: Built a compliance assessment tool that measures re-identification risk in published datasets, prices what it costs to reduce, and verifies its own answers with code that shares nothing with the engines producing them.
tags:
  - GRC & Risk Management
tech_stack:
  - Python
  - Streamlit
  - pandas
  - k-anonymity
  - l-diversity
  - t-closeness
  - UK GDPR
  - Article 29 WP216
  - type: github
    url: https://github.com/Antoine-Mindaoudou/Privacy-Risk-Dashboard
    label: Code
featured: true
status: Live
role: Sole developer and author
duration: 6 months
team_size: 1
highlights:
---

### Project Overview

Removing names from a dataset does not make it anonymous. That has been established since Sweeney's work in 2000, yet data marketplaces still publish de-identified microdata on the assumption that stripping direct identifiers is enough.

This was my MSc dissertation at Manchester Metropolitan University, graded Distinction. It is an interactive dashboard that quantifies re-identification risk in published microdata and prices what it costs to reduce. It profiles each column statistically rather than by name, reports the exposure of the raw file, then applies k-anonymity extended with l-diversity and t-closeness protection.

Two things make it different from the anonymisation tools already out there. Every guarantee is measured from the finished output rather than assumed from the requested parameters. And an independent module re-derives each one using code that shares no transformation logic with the engines.

**End-to-end flow:** Data moves through five stages, from ingestion and profiling to parameterisation, the privacy pipeline, regulatory assessment, and finally presentation and export.

<img src="Images/image1.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

---

### Technical Implementation

#### 1. Architecture

The system produces two different kinds of output: mathematical transformations of the data, and a legal judgement about the result. Keeping those separable drove the architecture, which runs across four tiers.

| Layer | Responsibility |
| --- | --- |
| Presentation | Renders the interface and collects input. Holds no privacy logic. |
| Orchestration | Sets stage order, handles errors, assembles the result payload. |
| Engine | One module per defence mechanism. |
| Primitives | Ingestion, statistical profiling, equivalence-class mathematics, generalisation strategies, metrics, fairness, release history, thresholds. |

There is exactly one crossing point between the interface and the backend, a single `run_pipeline` entry point. That decoupling is what makes every privacy decision unit-testable without a browser.

<img src="Images/image2.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

Three principles governed the build.

* **Single responsibility per module.** Each module does one thing.
* **Single source of truth.** Every algorithmic threshold lives in one `config.py`, including two separate k floors. A release below k = 5 fails. A higher floor of k = 10 governs unrestricted open publication. Holding these as two constants matters, because a single value would have the engine warning at exactly the k its own configuration declares acceptable.
* **Measured, never requested.** Asking for k = 5 is not the same as getting it. Every k, l and t value the system reports is read back from the finished file, not from the settings the user chose.

---

#### 2. Baseline Risk Quantification

Before any defensive transformation, the system formalises the threat model to quantify what the dataset already exposes. It builds equivalence classes over the quasi-identifiers assumed available to an external attacker, then measures the size of each class. The worst case is the isolated record, where the class size is one and the individual is unique in the release.

Risk is expressed as prosecutor risk, `1/|class|`, the probability of a correct match when an attacker already knows their target is present.

Column classification is purely statistical and ignores column names entirely, because headers like "Age" or "Salary" are often misleading, inconsistent or missing. The profiler uses two decoupled measures: distinct ratio, which flags columns behaving as keys, and Shannon entropy, which ranks quasi-identifiers by how sharply each partitions the population.

There is no "safe attribute". Sex is treated as a quasi-identifier despite holding only two values, because what matters is how much it narrows a search once combined with the other columns an attacker holds.

**Baseline Risk tab, Adult Census Income:** 32,561 records across 3,547 equivalence classes, 1,214 of them isolated. Entropy ranks the quasi-identifiers by how sharply each narrows an attacker's search.

<img src="Images/image3.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

---

#### 3. The Privacy Engines

k-anonymity neutralises record linkage but leaves attribute inference open. The pipeline therefore stacks three defences.

* **k-anonymity** applies full-domain generalisation followed by class-level suppression. Classes are removed intact rather than trimmed, so the guarantee holds exactly rather than approximately.
* **l-diversity** requires each equivalence class to hold at least l well-represented sensitive values, closing the homogeneity attack.
* **t-closeness** requires the distribution of the sensitive attribute within each class to sit within t of its distribution across the whole release.

Generalisation uses a Strategy pattern with five concrete strategies resolved by a registry, which first attempts whole-token name matching so that a column named "age-group" maps to the Age strategy while "wage" does not, then falls back on data type.

Enforcing t-closeness raises a problem that is easy to miss. The distance is measured against the distribution of the release itself, so every purge changes the thing the next class is measured against. The orchestrator resolves this by wrapping the l-diversity and t-closeness purges in a fixed-point convergence loop that re-evaluates, recalculates the global reference distribution, and purges violating classes until nothing further changes. Termination is guaranteed because each pass removes at least one whole equivalence class and the class count is finite.

<img src="Images/image4.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

---

#### 4. Regulatory Assessment

A dashboard reporting compliance-relevant metrics invites the question of what verdict those metrics support. A tool reporting that a release achieved k = 5 has answered a different question from the one the law asks.

The compliance engine implements the three identifiability criteria of the Article 29 Working Party's Opinion 05/2014 as computable findings: singling out, linkability and inference. I added a fourth covering cross-release composition, because a cross-release intersection attack re-identifies individuals in exactly the sense the test concerns.

Each finding is graded across four levels.

| Severity | Meaning | Effect on headline |
| --- | --- | --- |
| Pass | Criterion satisfied | None |
| Advisory | Worth knowing | None, ranks equal to Pass |
| Warning | Compliant but conditional | Sets headline to Warning if on an identifiability criterion |
| Fail | Criterion broken, data remains personal data | Fails the release outright |

A failure on any finding fails the release. Otherwise the headline takes the most severe of the identifiability findings alone, so a warning on linkability produces a conditional verdict while a warning on representativeness does not. That keeps the legal question and the data quality question separate.

**Two-tier verdict model:** Tier 1 holds the identifiability criteria and decides the headline. Tier 2 findings are recorded as documented caveats and are decisive only on failure.

<img src="Images/image5.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

Composition is handled by a persistent JSON ledger holding content-hashed dataset fingerprints. Where the ledger shows a prior export of the same source, the system warns before export rather than recording it afterwards, which is the only point at which the warning can still change the outcome.

---

#### 5. Independent Verification

An isolated verification module re-derives the achieved k, l and t values from the finished payload rather than reading what the engines reported. It imports nothing from the k-anonymiser, the l-diversity engine or the generaliser strategies.

This was not over-engineering. An early version of the system reported that a release had passed a check which had never actually run. In a tool someone relies on to decide whether data is safe to publish, that is the worst kind of failure, because it is silent.

Across all 40 evaluation runs the verification layer agreed with the engines. It also caught a defect that testing the engines individually had missed: every engine behaved correctly in isolation, while the t-closeness stage was quietly producing releases that broke the bound it was supposed to enforce. The fault only appeared when the stages ran together, because one stage changed something the next stage was measuring against.

---

#### 6. Disparate Impact Audit

Class-level suppression removes whatever is rare, and in demographic data rarity correlates with minority status. The fairness module compares suppression rates across the original pre-generalised subgroups, which is possible because every row keeps its source index through the pipeline.

**Fairness Audit tab:** Overall suppression of 13.79% hides a worst-hit subgroup losing 97.79% of its records, a disparity ratio of 7.09x, alongside the resulting shift in dataset representation.

<img src="Images/image6.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

---

### Evaluation

Ten Kaggle datasets spanning medical, insurance, employment, education, banking, telecommunications, demographic and transport domains, from 768 to 41,188 records. Each processed under four scenarios at the application's own default parameters rather than settings tuned in advance.

| Scenario | Configuration | Verdict | Retention range |
| --- | --- | --- | --- |
| A | Unprotected columns excluded | Pass, 10 of 10 | 86.21% to 100% |
| B | One column promoted to quasi-identifier | Pass 5, Fail 5 | 5.90% to 98.99% |
| C | All columns published | Warning, 10 of 10 | 86.21% to 100% |
| D | As C, audited on a different attribute | Warning, 10 of 10 | 86.21% to 100% |

---

### Key Outcomes

**A privacy guarantee only holds against the assumed attacker.** On the Adult Census Income dataset a release at k = 5 holds against an attacker limited to the four designated quasi-identifiers. Allow that attacker to exploit five further unprotected columns against the source file and 32,487 of 32,561 records, 99.77%, become uniquely identifiable. Exposure is not a property of the release alone but of the release together with an assumption about the attacker. The contribution here is making that assumption explicit and priced rather than implicit and unstated.

**The inference defence costs three times what the identity defence costs.** At k = 5 and generalisation level 1 the k stage removes 3.33% of records. The l-diversity purge then removes a further 10.46%. Any figure reporting k-anonymity alone hides that entirely.

**Single-setting figures mislead.** Sweeping k against the generalisation level shows suppression at k = 50 ranging from 0.09% to 70.43% depending only on how aggressively values were coarsened first.

<img src="Images/image7.png" style="display: block; margin-left: auto; margin-right: auto; margin-bottom: 5px;">

**The cost falls unevenly, and acting on the compliance warning can make it worse.** The baseline run suppresses 13.79% of records overall but removes 97.79% of the smallest ethnic category against 8.66% of the largest, a disparity ratio of 7.09. The remediation that produces a clean Pass removes that category entirely, all 271 records, along with all 311 in the next smallest. The disparity ratio then falls to 2.56, because the overall rate it divides by has risen faster than the subgroup rate could. A ratio describes relative treatment and cannot on its own describe absolute harm.

---

### What I would do differently

The architecture originally placed privacy-checking logic inside the presentation layer, which made the mathematical guarantees impossible to test in isolation and coupled security constraints to the rendering framework. Decoupling that required substantial refactoring.

Adding the verification layer, fairness audit and composition checks improved the artefact but pushed evaluation later than planned and left no time for a usability study with practising data protection officers, which remains the clearest gap.

The broader position the project takes is that anonymisation is not a binary state but a measurable spectrum with an observable cost. Tools that present privacy as a checkbox invite a false confidence that is itself a risk.