# Project discussion log

The submission is kept in [project-specification.md](../report/project-specification.md). This file records the project discussions, the reasoning behind decisions, and questions that remain open.

## 2026-11-20 — Week 2 requirements and current progress

The Lab 5 milestone calls for a cleaned dataset, an implemented baseline, and initial evaluation results. It accounts for 25% of the project grade. The project deliverables are in English.

The local DAIGT V2 archive contains 44,868 English essays across 15 topics. The fields checked contain no empty values. The proposed cleaning removes 12 duplicate rows, leaving 44,856 essays. The project script already contains logic for data checks, splitting, training, and evaluation. The final notebook and baseline scores had yet to be verified when we reviewed the folder.

## 2026-11-20 — Evaluation protocol and baseline

The agreed baseline is TF-IDF with logistic regression. The specification calls for three validation folds grouped by topic within the training set, with TF-IDF fitted inside each fold. On each test set, report F1 for the AI class, the share of human essays incorrectly flagged as AI, and the confusion matrix. The work plan schedules the comparison with Complement Naive Bayes for Week 3.

We found a discrepancy in the test split. The script gives both tests the same total size, but the test on familiar topics contains about 41% AI essays compared with about 26% for the held-out topics. The specification calls for matching both class counts. With the current held-out topics, the target for each test is 4,162 human essays and 1,429 AI essays. Correcting the split and verifying the baseline results remain open.

## 2026-11-20 — Course policy on AI assistance

We asked why the error audit mentions AI and whether the course explicitly permits an AI agent. The audit concerns errors in AI-assisted project work, such as proposed code or methodology. False positives from the essay detector belong in the model evaluation.

The Lab 4 Project Guidelines, pages 19 and 22, explicitly allow generative AI tools as engineering aids under student oversight. We found no explicit mention of Codex or code agents in the materials we checked. We interpreted the policy as allowing Codex to propose code that the group checks, tests, and can defend. The guidelines link to Moodle, which we could not access. The Lab 5 handout asks for 4–6 significant prompts and at least four concrete flaws caught in AI outputs, with at least one prompt and one flaw per student. The split discrepancy could be an audit entry if the script was AI-generated and the group verifies and documents the fix.

## 2026-11-20 — Why test on new topics?

We asked whether splitting essays from a single topic into training and test sets would be enough. We kept both tests because they answer different questions. The familiar-topic test measures performance on new essays, and the held-out-topic test measures performance on new writing prompts. For example, the detector can train on essays about cell phones at school and later be tested on a held-out topic such as grades for extracurricular activities. We added the explanation to the Week 2 section of the project specification.

## 2026-11-20 — Working documents

We confirmed that the Google Doc could be read and edited, added the Week 2 explanation there, and exported it to the local Git repository. We replaced the Word copy in the repository with Markdown so it would be easier to read in Codex and on GitHub. The team asked to keep the specification for submission and record ongoing project discussions in this separate file.

## 2026-11-20 — Week 2 submission checklist

The local repository contains the specification and discussion log. The notebook builder is still in the course workspace. For the Week 2 submission, move the reproducible baseline workflow into the project repository and complete these checks in order.

1. Export the cleaned dataset and summarize missing values, duplicate removal, text and metadata fields, and the human/AI label distribution.
2. Match the class counts across the two held-out tests. Check essay separation, prompt separation for the unseen-topic test, and the three grouped validation folds inside training.
3. Fit the TF-IDF and logistic regression baseline using training folds and record the validation and test results.
4. Report AI-class F1, the false positive rate on human essays, and the confusion matrix on both tests. Explain what changes on unseen topics and justify the baseline and split.

## 2026-11-20 — Moodle submission layout

We moved the specification to `report/` and the working discussion log to `ai_governance/`. We placed the three required governance files at the repository root as shown in the Lab 5 diagram and left their entries open for the team to document. The project notebooks will go in `notebooks/`. The final PDF and pinned dependencies are still pending.

## 2026-11-20 — Repository guide for AI agents

We added a root `AGENTS.md` to help new agents locate the submission and discussion log, pick up the Week 2 baseline, verify the evaluation protocol, and keep the required governance records.

## 2026-11-20 — Scope of the agent guide

We shortened the agent guide to cover how to work in the repository. The project specification provides the methodology, and this log records decisions and progress.

## 2026-11-20 — Recording substantial prompts and outputs

Nathan asked the agent to record each substantial project prompt with its output. [AGENTS.md](../AGENTS.md) now tells the agent to update the applicable logs before its final response. The Week 2 notebook review is the first entry in the [prompt log](../PROMPT_LOG.md#2026-11-20--week-2-notebook-review).

## 2026-11-20 — Class stratification and the new-topic test

A teammate noted that the Week 2 split preserves the minority-class share. The exported files have 39% AI essays in each set (3,120 of 8,000 in training and 780 of 2,000 in testing) and share all 15 topics. We found no identical essay in the two files. The current split therefore provides a test set for familiar topics. The notebook has prepared that set and so far reports cross-validation results from the training set. [Week 2 notebook](../notebooks/Week2.ipynb)

We want to evaluate the same model in two situations.

- **Familiar topics.** The model trains on some essays about cell phones at school. We test it on other essays about cell phones at school that it has never seen.
- **Unseen topics.** If we hold out driverless cars, every essay about driverless cars goes into the unseen-topic test. The model encounters that topic for the first time when we test it.

To build both final tests, reserve all essays from three topics before creating the training and validation sets. Then sample the familiar-topic test from the remaining topics, matching the number of human essays and the number of AI essays in the unseen-topic test. Use the leftover essays for training and validation. Evaluate the same fitted model on both tests and compare the AI-class F1 score and the percentage of human essays flagged as AI. This comparison shows how performance changes when the topic is new. [Evaluation protocol](../report/project-specification.md#9-evaluation-strategy-data-splitting-methodology-evaluation-metrics-and-validation-approach) · [Prompt and response](../PROMPT_LOG.md#2026-11-20--class-proportions-and-topic-holdout-in-week-2)

## 2026-11-20 — Week 2 submission handoff

We checked the current notebook against the Week 2 deliverables. The existing notebook explores the data, exports an 8,000/2,000 split from 10,000 essays, and evaluates a majority-class reference in cross-validation. To complete the submission, justify the dataset scope, regenerate the splits under the agreed topic protocol, and train and evaluate TF-IDF with logistic regression on both held-out tests. Submit the runnable notebook with its outputs, the cleaned data, and pinned dependencies. [Prompt and response](../PROMPT_LOG.md#2026-11-20--week-2-submission-requirements)

## 2026-11-20 — Week 2 notebook verification

GitHub main and local HEAD both point to `c6ce23f`. We replayed all eight code cells and reproduced both CSVs byte for byte. The confusion matrix added in `db0f11e` uses out-of-fold predictions from the majority-class model on the training essays. It contains 4,880 human essays correctly classified and 3,120 AI essays classified as human. The run reproduced 0.61 accuracy and 0.00 F1 for the AI class. The familiar-topic and unseen-topic evaluation of TF-IDF with logistic regression is still open, as are the dependency pins. [Prompt and response](../PROMPT_LOG.md#2026-11-20--verify-the-current-week-2-work)

## 2026-11-20 — Completion by Week 2 deliverable

The two exported subsets have zero empty fields, zero normalized duplicate essays within each file, and zero normalized text overlap between them. The full raw dataset has six groups of normalized duplicates covering 12 rows. The existing notebook checks for exact duplicates and reports initial cross-validation results from an implemented majority-class baseline. The explicit cleaning step, the two topic-based tests, and the TF-IDF logistic regression experiment remain open under the project specification. [Prompt and response](../PROMPT_LOG.md#2026-11-20--status-of-the-three-week-2-deliverables)

## 2026-11-20 — AI model attribution in the prompt log

We added a model field to each prompt entry and updated the repository instructions to record the assistant, model, and exact variant when known. We recorded the known Codex model family for entries from this chat and marked the two earlier models as not recorded. [Prompt and response](../PROMPT_LOG.md#2026-11-20--recording-the-ai-model)

## 2026-11-20 — Gaps in the pulled Week 2 report

The report documents the exploratory analysis, class-stratified split and majority-class cross-validation results. It uses a stylistic-feature title and plans a generator holdout. The agreed project question concerns held-out writing topics, so the report should distinguish the current experiment from the planned two-test protocol and measure TF-IDF with logistic regression before reporting scores. We also identified the distinction between exact and normalized duplicates, the need to report the human-essay false positive rate, and the potential influence of essay source on observed length differences. [Prompt and response](../PROMPT_LOG.md#2026-11-20--review-of-the-week-2-report)

## 2026-11-20 — Interpreting duplicates and essay length

Normalization revealed six pairs of essays with the same text after standardizing Unicode, case, and whitespace. Keeping one essay per pair removes six rows. Dropping both essays in each pair removes twelve, as the earlier draft script did. The report should state which rule the team applies. The observed mean lengths of 418 words for human essays and 329 for AI essays describe this corpus. Different writing conditions across sources could contribute to the gap.

## 2026-11-20 — Topic-based evaluation added to the Week 2 report

We added the planned three-topic holdout, matched familiar-topic test, and three prompt-grouped validation folds to the report. The existing five-fold experiment remains documented as work already completed. The generator holdout is described as an optional extension. [Updated Week 2 report](<../report/Week 2. Data Preparation and Baseline.md>)

## 2026-11-27 — Week 3 topic holdout and Lab 6

Week 3 removes all 12 rows belonging to six duplicate groups and uses the remaining 44,856 essays. The seeded holdout reserves “A Cowboy Who Rode the Waves”, “Grades for extracurricular activities” and “Phones and driving”. Both tests contain 4,162 human essays and 1,429 AI essays. The training set contains 33,674 essays across 12 topics. Each validation fold keeps its validation topics out of its training rows and fits TF-IDF inside the pipeline.

The grouped grid searches chose C = 4.0 for logistic regression and alpha = 1.0 for Complement NB. Soft voting had the highest AI-class F1 on the unseen-topic test (0.903). The vote and Complement NB each flagged 26 human essays (0.62%). Logistic regression flagged 129 (3.10%) and had an F1 of 0.896 on that test. [Week 3 notebook](../notebooks/Week3.ipynb)

## 2026-11-27 — Week 4 experiments

The Week 4 plan is to tune the soft-voting threshold, test logistic regression with character-level TF-IDF, and fine-tune DistilBERT. Settings will be chosen through validation grouped by prompt. [Week 4 experiment plan](../report/Week%203.%20Topic-Based%20Evaluation%20and%20Ensemble%20Learning.md#week-4-experiments)

## 2026-11-27 — Course governance policy and final submission plan

The Project Brief & Governance Policy grades the final submission on 14 group points and 6 individual defense points. It requires four modules with one owner each in `CONTRIBUTIONS.md`, 4–6 constrained prompts in `PROMPT_LOG.md`, and at least four verified AI errors in `AI_AUDIT.md`. Each student must author at least one prompt entry and one audit entry. Penalties apply to undisclosed AI use (−4), uncaught leakage (technical grade capped at 10/20), a missing individual entry (−2 per student), and a non-compliant archive (−2).

Consequences for the project:

- The brief assumes groups of four, and our group has three members. We need to confirm with the instructor how to split four modules among three students.
- The archive diagram places `PROMPT_LOG.md`, `CONTRIBUTIONS.md`, and `AI_AUDIT.md` at the root next to `ai_governance/`. `PROMPT_LOG.md` is currently inside `ai_governance/`, and the README still links it at the root.
- The current prompt log records every request, mostly as short unconstrained prompts from one student. The submitted log needs 4–6 selected prompts that show iteration from bare to constrained prompts: data schema, leakage boundaries, assumptions, and fallbacks. The full history can stay in `ai_governance/` as a working record.
- The random split and five stratified folds share all 15 topics. We must move to the topic holdout and grouped folds, and fit TF-IDF inside a pipeline, before reporting results.
- The final report must include uncertainty estimates, such as bootstrap confidence intervals on AI-class F1 and the false positive rate, and a discussion of failure modes, including source and topic confounds.

Open questions: module split for three students, the group number for the archive name, and which verified AI errors each student will document.

## 2026-11-27 — Project Guidelines compared with the governance brief

The 29-slide Project Guidelines complement the governance brief. Decisions and consequences:

- **Team size.** The guidelines allow teams of 2–4 students, so a three-person team is valid. We still need to agree how to divide the pipeline into modules with one owner each.
- **Governance counts.** The guidelines ask for 3–5 prompts and at least 3 audited errors, and the brief asks for 4–6 prompts and at least 4 errors. We will meet the stricter brief: 4–6 prompts and at least 4 errors, with at least one of each per student.
- **Governance location.** The guidelines place `PROMPT_LOG.md` and `AI_AUDIT.md` in an AI-governance folder, while the brief's archive diagram is ambiguous. We will keep both files in `ai_governance/` and confirm with the instructor. `AI_AUDIT.md` and `CONTRIBUTIONS.md` are still at the repository root.
- **Audit evidence.** Each audit entry must show the version update. We will link the commit before and after each correction.
- **Scope beyond the specification.** Step 2 asks for state-of-the-art benchmarks, a justified model calibration, a first "autoML" pipeline (data preparation, feature engineering, several standard algorithms, and hyperparameter optimization), risks, failure modes, and a prioritized plan. Step 3 asks for advanced versions of course algorithms, an ensemble, and one algorithm outside the course, such as a neural network, justified by a scientific paper. Our specification currently plans only logistic regression and Complement Naive Bayes, so the work plan must be extended.
- **Report.** The report must be in English, or the grade is divided by two. LaTeX earns 1–2 bonus points. We will follow the template: business scope, problem formalisation, methodology (missing values, imbalance, outliers, splitting, hyperparameters), results, and discussion.
- **Milestone weights.** Week 1 counts for 15%, Week 2 for 25%, Week 3 for 30%, and Week 4 for 30%.

Open questions: the module split, the final governance file location, and which out-of-course model and reference paper to use.

## 2026-11-27 — Results of the AI-generated Week 3 notebook (unmerged)

Claude Code generated and ran `notebooks/Week3.ipynb`. It holds out Exploring Venus, Facial action coding system, and Phones and driving (seed 0), removes 6 normalized duplicates (keeping the first copy), and tunes five TF-IDF pipelines with `GroupKFold(3)` by topic. On the unseen-topic test, the AI-class F1 ranges from 0.856 (linear SVM) to 0.935 (random forest), compared with 0.977–0.997 on familiar topics. 95% bootstrap intervals do not overlap between the two tests. Linear models flag 8–9% of unseen-topic human essays as AI, mostly on Exploring Venus (14.6%). A logistic-regression threshold chosen on out-of-fold training predictions lowers the unseen-topic FPR from 8.1% to 1.3%, while AI recall falls from 0.955 to 0.885. A teammate's separate Week 3 notebook uses different held-out topics. The team still needs to choose which notebook to keep and merge the other's additions.
