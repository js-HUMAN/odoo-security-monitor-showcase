# Guided product walkthrough

This is a screenshot-based demo of the working application. The screens were captured on **13 December 2026**. Names, accounts, event addresses and incidents belong to a synthetic local demonstration environment.

## 1. Start with the workload

The dashboard shows activity in the selected period, the latest alerts and the currently open incident workload. Severity appears Critical first; incident status follows the workflow order. The period selector offers This Week, This Month and Custom.

![Dashboard with current workload and recent alerts](../assets/screenshots/dashboard.png)

The current-workload totals cover open incidents across all dates. Period-based activity totals answer a different question: what was recorded during the selected range.

## 2. Inspect a detection

In this synthetic example, a successful CSV export contains 15,000 source records and exceeds a configured limit of 10,000. The alert states the reason and provides the supporting event, detection rule and incident links.

![Alert showing an export-limit explanation and the supporting event](../assets/screenshots/alert-explanation.png)

This alert demonstrates detection and investigation routing. It does not mean the export was blocked or that the activity was necessarily malicious. It is a historical sample from a separate rule; the active rules shown below are the current configuration.

## 3. Follow the team assignment

The linked automatic incident is already in Review. Its responsible team, lead and members are visible, along with the original detection rule and a readable initial description.

![Automatic incident in Review assigned to the Cyber Security Team](../assets/screenshots/automatic-routing.png)

The lead reviews the case and assigns eligible investigators. Investigation and quality assurance then follow the responsibility rules in [Workflow and roles](workflow-and-roles.md).

## 4. Review the detection configuration

The three active rules shown here cover large contact exports, repeated failed logins and out-of-hours data exports. Each includes a responsible team and severity. The threshold column is relevant to count-based rules; out-of-hours rules use the linked employee's Working Hours instead.

![Detection rules with severity, responsible team and thresholds](../assets/screenshots/detection-rules.png)

Only the security manager maintains rules. Cybersecurity users can inspect them without receiving rule-editing permission.

## 5. See the team directory

Team configuration identifies the lead for each service area. An incident also shows the selected team's members so the requester can understand who may handle it.

![Incident teams and their leads](../assets/screenshots/incident-teams.png)

## 6. Read the investigation outcome

The sample report below comes from a separate synthetic employee report: an unverified equipment-return email. Its written investigation result explains that the request could not be matched to an approved asset movement and that the equipment remained with the employee.

The case is awaiting quality assurance, so its closure time is correctly shown as not recorded. This example has no linked detection alert or evidence attachment. The report displays those empty sections explicitly rather than inventing supporting material.

[Open the generated sample PDF](../assets/reports/sample-incident-report.pdf)

![Generated investigation report for the equipment-return email case](../assets/screenshots/incident-report.png)

## A short presentation route

For an interview or project demonstration, start with the dashboard, open an alert, follow its incident to show team ownership, then explain the investigation and QA responsibilities. Finish with the sample PDF and the distinction between the application you built and its existing Odoo/OI framework foundation.

This public repository offers the walkthrough and screenshots. It does not provide a public login, shared demonstration credentials or an installable application package.

[Back to the project overview](../README.md)
