# Imaging centre predictive analytics: ML design document

Dec 25, 2026 · @Sree

## Overview

The system predicts how many boxes each project will complete by its due date, and recommends where to move operators so deadlines are met. It uses trained ML models on the centre’s existing activity time-tracking data, with no LLM calls.

**Problem.** A document imaging centre runs several client projects at once. Each box passes through prep, scan, index and quality control (QC), with rescans when QC fails. Today the centre manager sees what was done yesterday, but not whether each project will finish on time, so operator moves happen late.

**Goals**

- Forecast completion per project as a date range and a probability of meeting the SLA
- Show the bottleneck stage per project before WIP piles up
- Recommend operator reallocation across projects within skill and shift constraints
- Predict which boxes are likely to fail QC, so sampling focuses on them
- Estimate effort for new boxes and new engagements from history

**Success measures**

- Box-activity duration error (MAE) clearly below the per-activity average baseline
- Completion date forecast within the P10–P90 range for at least 80% of projects
- Fewer SLA breaches after reallocation recommendations are in use

## Scope

Version 1 is ML-only: trained models, a simulator, an optimiser and fixed rules. LLM-based agents are deferred to a later phase.

| In scope (v1) | Out of scope (v1) |
| --- | --- |
| Activity duration, throughput, QC failure and rework models | LLM agents, chat or natural-language questions |
| Monte Carlo completion simulator and what-if screen | Automatic reassignment without manager approval |
| Reallocation optimiser with manager approval | OCR or extraction accuracy models (content IDP) |
| Dashboards per role, threshold alerts | Records retention and disposal prediction |
| Weekly and monthly retraining pipeline | Multi-centre benchmarking |

## User roles and use cases

Each role gets predictions it can act on within its own authority; only the centre manager approves operator moves.

| Role | Use case | Output | Powered by |
| --- | --- | --- | --- |
| Centre manager | Will each project meet its SLA? | P50/P90 completion date, probability of on-time finish | Duration model + simulator |
| Centre manager | Where should operators move? | Suggested roster changes to approve | Optimiser |
| Centre manager | What if an operator is on leave or a shift is added? | Recalculated completion dates | Simulator (what-if screen) |
| Team lead | Which stage will back up this week? | Bottleneck stage and expected WIP per stage | Throughput forecast + simulator |
| Team lead | Which boxes are running abnormally long? | Live alert when a box exceeds its predicted time band | Duration model + threshold rule |
| Operator | Which box should I take next? | Next box ranked by deadline and skill | Rule over model outputs |
| QC reviewer | Which batches should I sample more heavily? | QC failure risk score per box or batch | QC failure classifier |
| Project manager | How much rework is coming? | Expected rescan pages per week | Rework model |
| Project manager | What effort and timeline should a new tender quote? | Estimated hours and turnaround | Intake effort model |

## Data sources and data model

All models train on the existing time-tracking database, plus a few reference tables that must be captured consistently. Accuracy is limited more by timer discipline than by algorithm choice.

**Source tables**

| Table | Key fields | Notes |
| --- | --- | --- |
| ActivityLog | LogId, BoxId, Activity, OperatorId, StartTime, EndTime, PausedMinutes, IsRework | One row per box per activity; the training label comes from here |
| Box | BoxId, ProjectId, PageCount, DocType, Condition, ReceivedDate, Status | Condition: stapled, bound, fragile, mixed sizes |
| Project | ProjectId, Client, TotalBoxes, DueDate, Complexity, SlaTarget |  |
| Operator | OperatorId, Skills, JoinDate, Shift | Skills: prep, scan, index, QC |
| QcResult | BoxId, Result, ErrorType, ReviewerId, ReviewedAt | Label for the QC classifier |
| Roster | Date, Shift, OperatorId, ProjectId, Activity | Planned assignment; input to the simulator |
| ScannerLog (optional) | ScannerId, BoxId, ImagesScanned, Jams, ScanSeconds | Needed only for the scanner model |

**Derived feature tables** (rebuilt nightly)

- **BoxActivityFeatures:** one row per completed box-activity, with duration minutes as the label and all features computed only from data before the box started
- **OperatorRolling:** each operator’s 7-day and 30-day average minutes per page by activity, and recent QC error rate
- **ProjectDaily:** boxes completed per project per day, headcount, and rework count

**Data capture rules for the app**

- Timers must stop on breaks and shift end; open timers older than 12 hours are flagged, not trained on
- DocType and Condition are set at prep, before scanning starts
- Every rescan creates a new ActivityLog row with IsRework set

## Model catalogue

The activity duration model is the core: every completion forecast, alert and reallocation is built on its predictions. The other models are added in later phases.

| Model | Predicts | Type and algorithm | Key features | Metric | Retrain |
| --- | --- | --- | --- | --- | --- |
| M1 Activity duration | Minutes for one box at one activity | Regression; LightGBM or FastTree (ML.NET) | Activity, project, doc type, page count, condition, operator, 30-day operator average, tenure, hour of shift, rework flag | MAE in minutes vs per-activity average baseline | Weekly |
| M2 Daily throughput | Boxes completed per project per day | Time series; SSA (ML.NET) or regression with lag features | Last 7 days output, planned headcount, weekday | MAPE per project | Monthly |
| M3 QC failure | Probability a box or batch fails QC | Binary classification; LightGBM | Operator, doc type, scan speed vs normal, time in shift, recent error rate | AUC; errors caught in top 20% flagged | Monthly |
| M4 Rework volume | Rescan pages per project per week | Regression on project-week aggregates | QC failure rate, doc mix, operator mix | MAE in pages | Monthly |
| M5 Intake effort (optional) | Total effort hours for a box at receipt | Regression | Page count, doc type, condition, project complexity | MAE in hours | Monthly |
| M6 Scanner degradation (later) | Jam or failure risk in the next N days | Classification on scanner trends | Scan time trend, jam rate, images since service | Recall of failures | Monthly |

**Cold start.** A new operator or project has no history. M1 therefore uses tenure and similar-project features beside the IDs, and falls back to the average of the most similar past project until 50–100 boxes are complete.

**Baseline first.** Before M1 ships, per-activity and per-operator rolling averages feed the simulator. M1 replaces them only after it beats them on the last 4 weeks of data.

## Completion simulator and reallocation optimiser

The models predict effort; the simulator turns effort into dates and probabilities, and the optimiser turns them into a roster. Neither is ML, and both are deterministic for the same inputs and seed.

**Completion simulator (Monte Carlo)**

1. Take every remaining box and activity for a project, including expected rework from M4.
2. For each, sample a duration from M1’s prediction plus its residual spread for that activity.
3. Push boxes through the stages with the rostered operators and shift hours, respecting stage order.
4. Repeat 1,000 times and record each run’s finish date.
5. Report P50 and P90 finish dates, the probability of finishing by the due date, and the stage with the longest queue.

The what-if screen changes only the simulator inputs: operators on leave, an added shift, a new due date or extra boxes.

**Reallocation optimiser (integer programming, Google OR-Tools for .NET)**

- **Decision:** hours each operator spends on each project-activity in the next shift or day
- **Objective:** minimise the expected SLA shortfall across projects, then minimise the number of operator moves
- **Constraints:** operator skills; shift hours; minimum staff per active project; at most one move per operator per shift; contractual project staffing where it applies
- **Inputs:** remaining effort hours per project-activity from M1 and M4, operator availability, due dates
- **Output:** a proposed roster with the projected change in on-time probability per project; the centre manager approves, edits or rejects it

```latex
\min \sum_{p} w_p \cdot \max\left(0,\; E_p - \sum_{o} h_{o,p}\right) + \lambda \sum_{o} m_o
```

E is remaining effort hours for project p, h is hours assigned from operator o, m counts operator moves, w weights projects by SLA penalty, and λ sets how much moves are discouraged.

## Training pipeline and MLOps

Training runs as a scheduled Azure DevOps pipeline, and a new model is deployed only if it beats the current one on recent data.

1. **Extract (nightly):** a SQL job or Azure Data Factory builds BoxActivityFeatures, OperatorRolling and ProjectDaily from the source tables.
2. **Clean:** drop zero or negative durations; cap durations at the 99th percentile per activity; exclude boxes still in progress; subtract logged pauses; exclude flagged open timers.
3. **Split by time:** train on all data up to 4 weeks ago and validate on the last 4 weeks. Never use a random split, because it leaks future patterns.
4. **Train:** a .NET console job runs ML.NET AutoML with a fixed time budget per model (for example 15 minutes for M1).
5. **Validation gate:** compare the candidate with the current production model and the average baseline on the validation weeks; promote only if MAE (or AUC for M3) improves.
6. **Register:** save the model .zip with version, training date range, row count and metrics to Blob Storage and a ModelRegistry table.
7. **Deploy:** the API picks up the new version through `PredictionEnginePool` file watching, with the previous version kept for rollback.
8. **Retrain cadence:** M1 weekly; M2 to M6 monthly; any model on demand when drift alerts fire.

**Leakage rule.** Every rolling feature for a box uses only activity rows that ended before that box’s activity started. The feature builder enforces this with an as-of timestamp per row.

## Serving architecture on .NET and Azure

The whole system runs on the existing .NET and Azure stack: ML.NET for models, ASP.NET Core for serving, Azure Functions for triggers and OR-Tools for optimisation.

*Diagram: Models train offline; the prediction API serves forecasts live (System architecture · training path and serving path)*

+ Top row: training path. Lower rows: serving path.
+ Time-tracking DB · Azure SQL: activity logs, boxes, projects operators, QC results
+ Feature build · Nightly SQL job or Data Factory builds training tables
+ Training job · ML.NET AutoML, time split, validation gate vs baseline
+ Model registry · Versioned .zip files in Blob Storage with metrics
+ Operator app · React or WinForms; starts and stops activity timers
+ Event trigger · Azure Functions on activity complete and on a schedule
+ Prediction API (highlighted) · ASP.NET Core with · PredictionEnginePool; logs every prediction
+ Planning engine · Monte Carlo simulator and OR-Tools optimiser
+ Role dashboards · Manager approves roster; leads, QC and operators view
+ Time-tracking DB → Feature build
+ Feature build → Training job
+ Training job → Model registry
+ Operator app → Time-tracking DB: writes logs
+ Operator app → Event trigger
+ Event trigger → Prediction API
+ Prediction API → Planning engine
+ Model registry → Prediction API: loads latest model
+ Planning engine → Role dashboards: forecasts and roster

Training runs offline and publishes versioned models; each completed activity triggers a fresh forecast through the API. Every prediction is written back to a PredictionLog table in the same database for monitoring.

| Component | Technology | Responsibility |
| --- | --- | --- |
| Time-tracking DB | Azure SQL | Source tables, feature tables, PredictionLog, ModelRegistry |
| Feature build | SQL Agent job or Azure Data Factory | Nightly rebuild of training and feature tables |
| Training job | .NET console app, ML.NET AutoML, Azure DevOps pipeline | Train, validate, register models |
| Model registry | Azure Blob Storage + ModelRegistry table | Versioned model files and metrics |
| Prediction API | ASP.NET Core, `PredictionEnginePool` | Endpoints such as `/predict/box-duration`, `/forecast/project/{id}`, `/simulate` |
| Planning engine | C# service, Google OR-Tools | Monte Carlo simulation and roster optimisation |
| Event trigger | Azure Functions, Service Bus | Re-forecast on activity completion; hourly SLA check |
| Dashboards | React UI (or Power BI for management reports) | Role views, what-if screen, approval of roster changes |

## Monitoring, data quality and risks

Every prediction is stored beside its actual outcome, so accuracy is measured continuously rather than assumed.

**Monitoring**

- PredictionLog table: model version, inputs hash, predicted value, actual value once known
- Weekly MAE per activity and per project; alert when it rises 20% above the validation MAE
- Forecast calibration: share of projects finishing inside their P10–P90 range
- Feature drift: weekly distribution of page count, doc type mix and operator mix against the training window

**Risks and mitigations**

| Risk | Effect | Mitigation |
| --- | --- | --- |
| Timers left running or not paused | Noisy labels, inflated durations | Capture rules in the app, open-timer flag, 99th percentile cap |
| New operators or projects | Poor early predictions | Tenure and similar-project features; average fallback for first 50–100 boxes |
| Feature leakage | Good test scores, poor production accuracy | As-of timestamps in the feature builder; time-based split |
| Operator ID used as a feature | Perceived as individual surveillance | Use for prediction only; no operator ranking screens without HR agreement |
| Optimiser suggests too many moves | Floor disruption, low trust | Move penalty λ, one move per operator per shift, manager approval |
| Client data in training tables | Confidentiality breach | Train on metadata and timings only, never document content; role-based access |

## Roadmap and open questions

Version 1 takes about 12 weeks in four gated phases. Phases 1 and 2 alone answer the centre manager’s main question: how many boxes will be finished, and will the deadline be met.

*Diagram: Version 1 ships in four phases over 12 weeks (Roadmap · 4 phases, 4 gates)*

+ Phase 1: Foundation · Weeks 1 to 3 · Clean data, capture rules, baselines and Monte Carlo simulator
+ Gate: data clean, ◇ · baseline demoed
+ Phase 2: Core model (highlighted) · Weeks 4 to 6 · M1 duration model replaces averages; prediction API live
+ Gate: M1 beats ◇ · baseline MAE
+ Phase 3: Optimiser · Weeks 7 to 9 · OR-Tools roster recommendations with manager approval
+ Gate: first roster ◇ · approved
+ Phase 4: Quality · Weeks 10 to 12 · M3 QC failure and M4 rework models; drift monitoring
+ Gate: v1 sign-off ◇ · QC catch rate up

Each phase starts only when the previous gate is met. Later phases, outside v1: the scanner degradation model, LLM-based agents for what-if questions and briefings, and multi-centre benchmarking.

**Open questions**

- How many months of clean activity logs exist today, and for how many projects?
- Are pauses and breaks logged consistently, or must durations be cleaned retroactively?
- Is box condition (stapled, bound, fragile) captured at prep today?
- What SLA penalties or priorities should weight projects in the optimiser?
- Are there contractual rules that fix operators to specific client projects?
- Has HR agreed how operator-level predictions may be shown?
