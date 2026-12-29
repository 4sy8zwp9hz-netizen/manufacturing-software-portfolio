# Matthew Chung

<img src="assets/matthew-chung-headshot.jpg" alt="Matthew Chung — AI-generated headshot" width="128" height="128" align="right">

**[View the portfolio website](https://4sy8zwp9hz-netizen.github.io/matthew-chung-portfolio/)**

## Quality Engineering, Manufacturing Analytics & Digital Operations

I’m a Staff Quality and Data Engineer with seven years in supplier quality. I investigate semiconductor yield losses, evaluate reliability, and conduct technical audits. I also build the software that makes this work repeatable for engineers, technicians, and operations teams.

Two flagship systems support this work. The **Manufacturing Yield Platform** connects process, wafer, and chip yield with the manufacturing history behind each result. The **Manufacturing Application Platform** delivers engineering tools through shared browser access and centrally managed operation.

Start with the investigations to see how I turn manufacturing questions into evidence. Then explore the two flagships to see how I prepare that evidence and deliver tools that support further investigation and daily operations.

## At a glance

- **Supplier quality:** I qualified **10+ distinct chemical manufacturing plants** to supply high-purity materials for semiconductor production. My work included technical audits, designed experiments, and production trials.
- **Yield investigations:** Engineers can trace yield shifts across 17,000+ wafers using 430,000+ prepared process-yield records and **34 months of inspection history** (November 4, 2026 snapshot). As of December 29, 2026, the platform held **900M+ stored test measurements** across active and retained historical records.
- **Shared use:** In November 2026, the platform logged **3,462 app opens and reloads** and **429 distinct client IPs**.
- **End-to-end ownership:** manufacturing problem definition, data analysis, software development, validation, rollout, and ongoing support.

[Data scale and scope](case-studies/YIELD.md#data-scale) · [Usage measurement](case-studies/MANUFACTURING_APPLICATION_PLATFORM.md#measured-use)

## Start with the engineering investigations

**What changed? Which population is affected? What evidence should guide the next engineering action?**

Explore an electrical resistance shift and a qualification/burn-in study. The reports show which groups were compared, how the findings change under closer examination, and what the evidence can support. Interactive charts and supporting methods let reviewers follow the reasoning behind the findings.

<a href="https://4sy8zwp9hz-netizen.github.io/webpage_presentation_example/"><img src="assets/investigations-preview.png" alt="Preview of the manufacturing investigations landing page, featuring resistance and reliability studies" width="640"></a>

**[Open the investigations](https://4sy8zwp9hz-netizen.github.io/webpage_presentation_example/)**

*These linked reports use anonymized observed data, as described on the study site. The software demos in this portfolio use synthetic data.*

<details>
<summary>Try an investigation workflow with fictional data</summary>

**[Open the interactive qualification demo](https://qualification-studio.orange-rat-4119.chatgpt.site)** · [Source code](demos/qualification-studio) · [Case study](case-studies/QUALIFICATION_RELIABILITY_INVESTIGATION.md)

Change products and periods, compare run mates, inspect individual device measurements, and export the selected data. Meeting minutes connect review decisions to evidence and follow-up.

[![Interactive qualification investigation with synthetic data](assets/qualification-studio-demo.png)](https://qualification-studio.orange-rat-4119.chatgpt.site)

*Runnable public demo with fictional records and screen limits.*

</details>

## Two flagship systems behind the work

### 1. Manufacturing Yield Platform — the analytical foundation

I built the dashboard so engineers can start at the stage where yield shifted and trace the change to the affected work orders, wafers, and chips. A failure breakdown shows which categories account for the loss; linked wafer maps let engineers check whether inspection and test patterns appear at the same chip positions.

The pipeline refreshes yield summaries automatically on a schedule, including corrections to historical records. Engineers open a prepared view and load inspection or test detail for the wafers they select. If a refresh fails, the last validated dataset stays available while the pipeline retries.

![Synthetic Yield Overview](assets/yield-summary.png)

*Public synthetic application screenshot. The production-scale counts above describe the internal system, not the size of this demo.*

**[Read the yield case study](case-studies/YIELD.md)** · [Application source and setup](https://github.com/4sy8zwp9hz-netizen/manufacturing-analytics-platform) · [Explore wafer comparisons and maps](case-studies/WAFER_QUALITY_INVESTIGATION.md)

### 2. Manufacturing Application Platform — shared tools in daily use

I built and operate a shared manufacturing software platform that brings engineering applications into one browser portal, with centralized hosting, updates, health monitoring, and recovery. Engineers can query manufacturing data, compare equipment statistically, investigate wafer patterns, and complete workflows such as shift handoff and maintenance.

Browser access replaces individual application installs and local version management. Two hosts share application workloads, with a manual failover mode for running the portal on a surviving host.

In November 2026, the platform recorded **429 distinct client IPs** across both hosts. That counts observed network addresses, not individual people.

[![Stat Tools synthetic demo: select a process, equipment, and dates to compare wafer measurements](assets/platform-stat-tools.jpg)](https://engineering-workspace-demo.holykungfu.chatgpt.site/#stats)

*Explore an engineering tool delivered through the shared platform: select a population and compare measurements. Independent fictional-data demo.*

**[Try the fictional demo](https://engineering-workspace-demo.holykungfu.chatgpt.site/#stats)**

**[Read the platform case study](case-studies/MANUFACTURING_APPLICATION_PLATFORM.md)** · [See operational workflows](case-studies/LEAN_DIGITAL_OPERATIONS.md)

## Follow the work further

These examples extend the two flagships into specific engineering decisions and daily workflows.

| Area | Examples |
|---|---|
| Investigate quality and process questions | [Compare wafers and trace spatial patterns](case-studies/WAFER_QUALITY_INVESTIGATION.md), [evaluate qualification and reliability](case-studies/QUALIFICATION_RELIABILITY_INVESTIGATION.md), and [investigate process response](case-studies/GRATING_PROCESS_ANALYTICS.md) |
| Support daily manufacturing decisions and follow-through | [Maintenance, request fulfillment, and monitoring workflows](case-studies/SUPPORTING_ENGINEERING_TOOLS.md); [production visibility and shift handoff](case-studies/LEAN_DIGITAL_OPERATIONS.md) |
| Technical direction and ownership | [Engineering leadership across the ecosystem](case-studies/ENGINEERING_LEADERSHIP.md) |

## Personal project: cloud-hosted small-group app

I built and deployed a mobile-friendly schedule and household attendance app for a small group using Flask, Google Sheets, and Google Cloud Run. This personal project extends my application work into internet-facing cloud hosting. The no-login demo below uses fictional data and runs entirely in the browser; it does not connect to the live app or backend.

<a href="https://small-group-demo.orange-rat-4119.chatgpt.site"><img src="assets/small-group-demo.png" alt="Fictional small-group schedule and household attendance demo" width="640"></a>

**[Try the demo](https://small-group-demo.orange-rat-4119.chatgpt.site)** · [Demo source](demos/small-group-demo)

## Engineering range

- **Manufacturing and quality:** yield, Pareto, SPC, wafer/lot traceability, inspection/test analysis, WIP, and digital standard work.
- **Data and applications:** Python, SQL Server-compatible access, pandas, Parquet, Dash/Plotly, responsive workflows, caching, and targeted retrieval.
- **Production software:** incremental ETL, tests, configuration, centralized hosting, background refresh, logging, and recovery.

## What I own

I own problem definition, application architecture and development, analytical logic, workflow design, validation, deployment integration, troubleshooting, and support. I work directly with process, manufacturing-system, database, and IT owners; their source systems, enterprise infrastructure, and process approvals remain their responsibilities.

## Confidentiality

Public software examples use synthetic data, generic terminology, and clean-room implementations. They exclude employer source code, credentials, network details, database object names, production records, and confidential process rules. Only aggregate scale and usage measures are reported here. The separately linked investigations describe their anonymized observed-data basis on the study site.

## Repository map

```text
case-studies/   Detailed engineering case studies
assets/         Public previews and synthetic visuals
demos/          Runnable synthetic demos
docs/           Supporting portfolio documentation
tools/          Repository validation utilities
.github/        Continuous validation
```

## Contact

- Email: [matthewvchung@gmail.com](mailto:matthewvchung@gmail.com)
- LinkedIn: [Matthew Chung](https://www.linkedin.com/in/matthew-chung-292a0446/)

## License

Documentation and original diagrams are released under the [MIT License](LICENSE). The linked Yield application has its own license and repository history.
