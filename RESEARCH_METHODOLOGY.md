# Research Method

[English](RESEARCH_METHODOLOGY.md) · [繁體中文](RESEARCH_METHODOLOGY.zh-TW.md)

Development research is iterative: agents use observed results to generate hypotheses, refine strategies, search parameters, and evaluate portfolio contributions. Exploratory trials record data exposure, selection and results. Stage 1–4 analytical methods and historical evidence remain available; current research questions determine the path.

The portfolio research direction evaluates strategies and components by their marginal contribution under shared capital. Its implementation status is tracked in the private repository.

```mermaid
flowchart LR
    A[Event information]
    B[Post-event paths]
    C[Execution economics]
    D[Strategy lifecycle]
    E[Portfolio contribution research]
```

## Method and authority

**Point-in-time data.** Strategy decisions use information available at the simulated decision time. Data gaps remain explicit.

**Exploration and confirmation.** Exploratory research uses observed results and records its trials. New confirmatory experiments freeze their design and criteria before observing target results; independent validation uses unexposed data.

**Analysis does not grant authority.** Interpretation addresses effect, uncertainty, selection, coverage, and limits on claims. Research results do not grant trading or capital authority.

**Scientific critique without invented authority.** Methodology and evidence reviewers can provide independent critique for substantive design or interpretation decisions. Their feedback can improve judgment but does not create a mechanical gate or Human authorization.

**Research autonomy.** Agents design, execute and iterate Development research. New confirmatory experiments follow their own contracts. Protected Holdout access remains Human-authorized; consumed holdout data cannot become a tuning set.

**Research publication is not deployment.** Committed research results can be integrated into Git history through the shared publication workflow. This does not mean strategy approval, deployment, or capital permission.

Research and Trading have separate authority boundaries. No mechanical pass, agent review, or CI integration silently upgrades a hypothesis into a live strategy.
