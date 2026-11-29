# Research Method

[English](RESEARCH_METHODOLOGY.md) · [繁體中文](RESEARCH_METHODOLOGY.zh-TW.md)

Development research is iterative: agents use observed results to generate hypotheses, refine strategies, search parameters, and evaluate portfolio contributions. Exploratory trials record data exposure, selection and results. The existing event-research campaign is one research path; its stages ask progressively stronger questions.

The portfolio research direction evaluates strategies and components by their marginal contribution under shared capital. Its implementation status is tracked in the private repository.

```mermaid
flowchart TD
    A[Stage 1: Market-event information] --> B[Stage 2: Post-event paths]
    B --> C[Stage 3: Execution economics]
    C --> D[Bounded Stage4A preparation]
    D --> E[Human-authorized Stage 4 formal]
    E --> F[Frozen candidate and protected validation]
```

## Method and authority

**Point-in-time data.** Strategy decisions use information available at the simulated decision time. Data gaps remain explicit.

**Exploration and confirmation.** Exploratory research uses observed results and records its trials. Confirmatory experiments freeze their design and criteria before observing the target results; independent validation uses unexposed data. The existing staged campaign retains its preregistration and Git seal contract.

**Separate evidence from verdicts.** A successful formal dispatch is not a scientific `ADVANCE` decision. Mechanical criteria test frozen rules; interpretation addresses effect, uncertainty, selection, coverage, and limits on claims.

**Scientific critique without invented authority.** For substantive design or interpretation decisions, the `research-campaign-operator` Skill calls for two separately scoped agent perspectives—methodology and evidence—coordinated by a main Research Agent. Feedback can improve judgment but is not an independent validation gate, Host-certified scientific approval, or Human authorization.

**Research autonomy.** Agents design, execute and iterate Development research. The existing staged campaign uses fresh dispatch for Stage 1–3 formal runs and bounded Stage4A preparation. Stage 4 formal, correctness/VOID, consumed-round repair, Forecast Evidence, and Protected Holdout remain Human-controlled. A consumed holdout cannot become a tuning set.

**Terminal evidence is not deployment.** A campaign's terminal lineage inventory may be sealed as READY, published, and integrated into `main` through the existing GitHub workflow. READY and even favorable Development findings are research provenance—not strategy approval, deployed status, or capital permission.

Research and Trading have separate authority boundaries. No mechanical pass, agent review, or CI integration silently upgrades a hypothesis into a live strategy.
