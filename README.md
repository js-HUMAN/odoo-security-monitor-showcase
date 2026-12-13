<p align="center">
  <img src="assets/brand/icon.png" width="88" alt="Security Monitor application icon">
</p>

<h1 align="center">Odoo Security Monitor</h1>

<p align="center">From security events to accountable investigations.</p>

<p align="center"><strong>A project by Ali Habib</strong><br>Odoo 19 · Python · PostgreSQL · OWL · QWeb</p>

Security Monitor is a custom Odoo addon that connects selected security events to detection rules, alerts and team-owned incident investigations. Employees can also report incidents directly, follow their progress and review the investigation outcome.

**Public portfolio:** this repository contains the project overview, interface screenshots and a sample report. Application source code and private OI addons are not distributed here. All case data shown is synthetic.

![Security dashboard showing recent alerts, severity, workflow status and event activity](assets/screenshots/dashboard.jpg)

**Explore:** [Guided walkthrough](docs/walkthrough.md) · [Project case study](docs/project-overview.md) · [Workflow and roles](docs/workflow-and-roles.md) · [Verification and scope](docs/verification-and-scope.md) · [Sample PDF report](assets/reports/sample-incident-report.pdf)

## The problem

An unusual export or a reported phishing email needs an owner, supporting context and a clear outcome. Scattered logs and informal messages make it difficult to tell who is investigating, what evidence supports the case and whether the result has been reviewed.

This project brings those steps into Odoo, alongside the users, teams and employee working schedules already used by the organisation.

## What I built

| Capability | What it provides |
| --- | --- |
| Security event capture | Records supported login credential checks and successful CSV/XLSX exports with relevant audit context. |
| Rule-based detection | Evaluates repeated failed logins, large exports and exports outside employee working hours. |
| Explainable alerts | Links each alert to supporting events and a saved snapshot of the rule that triggered it. |
| Automatic team routing | Uses the rule's responsible team to send a new automatic incident to Review. |
| Incident management | Supports employee reports, team review, multiple investigators, written findings and quality assurance. |
| Controlled collaboration | Provides case discussion, private attachments and access checks for incident participants. |
| Workload dashboard | Shows recent alerts, current open workload and period-based activity with record navigation. |
| PDF reporting | Produces an incident summary containing the case details, findings and evidence inventory. |
| Login access policy | Supports configurable country and IP/network restrictions with controlled administration. |

## How a case moves forward

```mermaid
flowchart LR
    A[Employee report] --> B[New]
    B --> C[Review]
    D[Security events] --> E[Detection rule]
    E --> F[Alert and automatic incident]
    F --> C
    C --> G[Investigate]
    G --> H[Quality Assurance]
    H --> I[Closed]
    H -->|Further work required| G
    C -->|Rejected with a reason| J[Rejected]
```

The team lead reviews the case and selects investigators from the responsible team, including the lead when appropriate. Investigators submit a written report. Manual cases return to the requester for quality assurance; automatic cases use the configured team-lead review path, with an independent manager fallback when the lead investigated the case.

[Read the workflow and responsibility rules →](docs/workflow-and-roles.md)

## A closer look

### Explain the alert, then identify the owner

An alert describes the triggering activity and links its supporting events to the incident. The incident shows the responsible team, team lead and members.

<table>
  <tr>
    <td width="50%"><a href="assets/screenshots/alert-explanation.jpg"><img src="assets/screenshots/alert-explanation.jpg" alt="Alert explanation with supporting export event"></a></td>
    <td width="50%"><a href="assets/screenshots/automatic-routing.jpg"><img src="assets/screenshots/automatic-routing.jpg" alt="Automatically routed incident in Review with team lead and members"></a></td>
  </tr>
</table>

### Configure detection around business context

Rules combine the event type, relevant threshold or schedule, severity and responsible team. Out-of-hours detection uses the Working Hours assigned to the linked employee profile.

![Three active detection rules with their responsible teams and severities](assets/screenshots/detection-rules.jpg)

### Share an investigation outcome

The generated report gathers the initial description, linked alerts, findings, evidence metadata and written investigation report. Evidence files remain separate from the PDF.

[View the sample report →](assets/reports/sample-incident-report.pdf)

<p align="center">
  <a href="assets/reports/sample-incident-report.pdf"><img src="assets/screenshots/incident-report.png" width="520" alt="One-page generated incident report for a synthetic equipment-return email case"></a>
</p>

## My contribution and the technology

I designed and implemented the Security Monitor addon: event capture, detection logic, alert explanations, team routing, incident-specific access rules, workflow integration, evidence handling, the OWL dashboard and QWeb incident reporting. I also developed automated model and browser tests and refined the interface through review and testing.

| Layer | Technology / responsibility |
| --- | --- |
| Application framework | Odoo 19, its ORM, record rules, mail/chatter and scheduled actions |
| Application logic | Python and PostgreSQL |
| Dashboard | OWL JavaScript components, XML templates and SCSS |
| Incident reporting | QWeb PDF reports |
| Workflow foundation | Integration with the existing private OI workflow addon, `oi_workflow` |
| Verification | Odoo model tests and browser-based checks |

Odoo and the OI workflow framework are existing platforms used by this project. Their authors retain their respective rights. The OI addon source, internal documentation and distribution files are excluded from this repository.

## Project status

The current implementation is presented here as a portfolio project, with screenshots captured from the working local application on **13 December 2026**. This repository is a showcase, not an installable addon or a public hosted service.

The implemented scope and its limits are documented in [Verification and scope](docs/verification-and-scope.md). The examples demonstrate software behaviour using synthetic records; they do not represent actual security incidents or measured production results.

## Author

**Ali Habib** · [GitHub profile](https://github.com/js-HUMAN)

> Developed an Odoo 19 security monitoring and incident management addon with rule-based detection, automatic team routing, role-based investigations, evidence handling, an OWL dashboard and PDF reporting.

See [copyright and attribution](COPYRIGHT.md) for the scope of the public materials.
