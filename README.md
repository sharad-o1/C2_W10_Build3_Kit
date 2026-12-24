# Support inbox triage for an Indian digital bank

A system that reads each message in a bank's support inbox and sends it to one of seven queues (FRAUD, CARDS, CHARGES, TRANSFERS, TOPUPS, ACCOUNT, CASH) or hands it to a person (HUMAN). Today a person reads every message, which the bank's cost model prices at Rs 12,000 per 1,000 messages. The goal is to cut that cost without letting a single fraud message wait in the wrong queue.

Build 3, Cohort 2, IIT Gandhinagar PG Diploma in AI-ML and Agentic AI Engineering. The client and every business figure are invented for teaching. Freshworks and Freshdesk are named to make the scenario concrete; Freshworks did not supply this project or its data.

## My role: Product and Field Owner

This repository holds the project kit and my product work for the team:

- **Product requirements** (`docs/PRD.md`): the problem in the client's money, what each wrong call costs, scope and non-goals, success targets tied to the bank's five acceptance terms, the alternatives to eliminate, and the guardrails that send a message to a person.
- **Cost model** (`docs/COST_MODEL.md`): the per-message cost of every outcome and the break-even rules that decide when auto-routing beats a person.
- **Field sample B brief** (`docs/FIELD_B_BRIEF.md`): how we collected realistic messages from people outside the team, including UPI, IMPS, NEFT, KYC and Hindi-English mixed text that the public training data lacks.

The team trained the models and ran the frozen test in our group repository, so model code and results are not in this one.

## How a message flows

```mermaid
flowchart LR
  A[Customer message arrives] --> B{Empty, or not about banking?}
  B -- yes --> H[HUMAN: triage agent reads it]
  B -- no --> C{Model confident enough?}
  C -- no --> H
  C -- yes --> D{Looks like fraud?}
  D -- yes --> F[FRAUD queue: fraud desk freezes card]
  D -- no --> Q[One of six queues: queue agent]
  Q --> R{Queue agent: right queue?}
  R -- no --> X[Agent re-routes, Rs 40]
  R -- yes --> Z[Solved]
  H --> Z
  F --> Z
```

## What each wrong call costs

From the bank's illustrative cost model in `client/accept.py`:

| Outcome | Cost per message |
|---|---|
| Auto-routed to the right queue | Rs 0 |
| Handed to a person | Rs 12 |
| Auto-routed to the wrong queue | Rs 40 |
| Fraud message auto-routed to a wrong queue | Rs 2,040 |

What that implies:

- Auto-routing beats a person only when the chance of being wrong is under 30% (Rs 40 x P(wrong) < Rs 12).
- For anything that might be fraud, the chance of being wrong must stay under about 0.6%, so a possible fraud message never goes to another queue: it goes to FRAUD or to a person.
- At the client's limits (70% auto-routed, 3% misroutes, no fraud missed) the cost is about Rs 4,440 per 1,000 messages. The Rs 12,000 ceiling is loose; fraud and out-of-scope messages are the terms to defend.

## The bank's acceptance terms

| Term | Client limit on the frozen test | Our stricter target on validation |
|---|---|---|
| Fraud messages auto-routed to a wrong queue | at most 4 of 240 | at most 1.0% |
| Out-of-scope messages auto-routed | at most 30 of 300 | at most 7% |
| Misroutes among auto-routed messages | at most 3% | at most 2.2% |
| Messages auto-routed | at least 70% | at least 74% |
| Cost per 1,000 messages | below Rs 12,000 | below Rs 9,000 |

Targets on validation are stricter because validation is used for tuning and the frozen test is read once.

## Guardrails

The system hands a message to a person when it is empty, not about banking, nonsense, in an unsupported language, below the confidence threshold, or a possible fraud message that the model is not confident is FRAUD. Any internal error also falls back to HUMAN instead of crashing. Each rule and its test is listed in `docs/PRD.md`.

## What is in this repository

| Folder | What it holds |
|---|---|
| `client/` | The bank's files, used unchanged: queue definitions, the intent-to-queue map, the keyword router rules, the data builder and the acceptance scorer |
| `docs/` | PRD, cost model, field sample B brief, error tags, and templates for the data audit, decision log and contributions |
| `prompts/` | Prompt guides used during the build |
| `tools/` | Daily project-check scripts |
| `data/`, `src/`, `models/`, `results/`, `video/` | Folder guides for where the team's data, code, models and results go |

## How to run it

```bash
bash setup.sh                    # installs CPU-only PyTorch and the libraries
python client/build_data.py      # downloads and checks the public data; builds the frozen test and field samples
python client/accept.py score --gold data/splits/val.csv --pred results/val/<system>.csv --out results/val/<system>.json
```

`client/accept.py` also checks for train/validation leaks (`leaks`), labeller agreement on field sample B (`agree`) and runs the one official frozen-test score (`test`). See `client/README.md`.

## Data sources and licences

- Banking77: Casanueva et al. (2020), "Efficient Intent Detection with Dual Sentence Encoders", PolyAI. CC BY 4.0. https://github.com/PolyAI-LDN/task-specific-datasets
- CLINC150: Larson et al. (2019), "An Evaluation Dataset for Intent Classification and Out-of-Scope Prediction", EMNLP. CC BY 3.0. https://github.com/clinc/oos-eval
- Field sample B: messages written for this project by people outside the team, with personal details removed.

The files in `client/` come from the client and are used unchanged.
