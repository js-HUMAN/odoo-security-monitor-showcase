# Project case study

## Context

Security activity and incident reports become useful when someone can investigate them and record an outcome. I built Security Monitor to connect selected Odoo activity with a practical reporting and investigation process inside the same application.

The intended users include employees reporting a concern, team leads reviewing incoming work, investigators documenting findings and a security manager maintaining detection and access configuration.

## Goals

- Preserve enough event context to explain why a rule triggered.
- Give each incident a responsible team and clear stage owner.
- Use employee profile working hours rather than maintaining a second schedule directory.
- Keep case access and workflow actions under server-side controls.
- Provide a useful workload view and a readable investigation report.

## The solution

### From activity to a routed case

The module captures supported activity and stores security events. A background processor evaluates enabled detection rules. A matching rule produces an alert with supporting events, an explanation and a rule snapshot. Its responsible team is copied to a newly created automatic incident, which enters Review for that team's lead.

Related detections can reuse an eligible open automatic incident within the configured grouping window. This keeps repeated activity together without treating every alert as a new investigation. It is rule-specific grouping, rather than a general risk-scoring or correlation engine.

### From employee report to reviewed outcome

An employee selects a responsible team when reporting an incident. The interface shows the team's lead and members. The lead reviews the report and assigns one or more investigators from that team. Investigators document findings and submit a written report for quality assurance.

The quality assurance owner can accept the result or return the case for further work. A rejected case records the reason. Workflow history and discussion provide context for subsequent reviews.

### From records to a workload view

The dashboard separates period-based activity from current workload. Events, alerts and incident activity use the selected calendar period; open-incident counts include the current unresolved workload across dates. This distinction prevents older unresolved cases from disappearing when a user chooses a recent reporting period.

This Week, This Month and Custom periods follow the user's timezone. Metric buttons open the records behind the displayed totals. Severity is ordered by urgency and status follows the workflow sequence.

## Decisions that shaped the project

| Decision | Reason |
| --- | --- |
| Extend the existing Odoo/OI workflow foundation | Keep familiar states, approval patterns and activities while implementing incident-specific responsibilities. |
| Select a team before an investigator | Let employees report to a service area while the lead manages the assignment. |
| Allow more than one investigator | Support cases that require several people within the responsible team. |
| Store alert evidence and a rule snapshot | Retain the explanation of a detection even when the rule is edited later. |
| Use the employee's Working Hours | Reuse the organisation's existing HR schedule data. |
| Apply permissions on the server | Prevent UI visibility alone from becoming the access-control boundary. |
| Keep evidence files outside the PDF | Make the report useful to read while preserving separate attachment access controls. |

## My work

My implementation covers the addon-specific data models, capture hooks, detection rules, alert generation, team routing, incident permissions, workflow integration, attachment handling, dashboard and reports. I also wrote automated tests covering behaviour and access restrictions and incorporated feedback from workflow and interface reviews.

The underlying Odoo platform and private OI workflow framework remain third-party components. This case study describes the application I built around them; it does not distribute those components or their internal implementation.

## Outcome and boundaries

The project demonstrates a working path from selected security events and employee reports to team review, investigation, quality assurance and closure. The screenshots and sample PDF show the implemented interface using synthetic records.

This portfolio does not claim a production deployment, an independent security certification, complete Odoo activity coverage or a measured reduction in incident response time. See [Verification and scope](verification-and-scope.md) for the supported behaviours and limitations.

[Back to the project overview](../README.md)
