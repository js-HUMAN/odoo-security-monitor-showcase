# Workflow and roles

## Workflow

**New → Review → Investigate → Quality Assurance → Closed**

Rejected is a separate final outcome. Return and rejection actions require a reason where configured; a quality assurance return sends the case back for investigation.

| Stage | Purpose | Responsible user |
| --- | --- | --- |
| New | Prepare an employee report and choose the responsible team. | Requester |
| Review | Check the report and assign investigators from the selected team. | Team lead |
| Investigate | Record findings, collaborate and submit a written investigation report. | Assigned investigator(s) |
| Quality Assurance | Review the written outcome, accept it or return it for more work. | Requester for manual reports; the automatic-case QA owner described below |
| Closed | Preserve the reviewed outcome and case history. | Completed workflow |

The lead is eligible to be an investigator for their own team. Holding the lead role alone does not grant the investigator's actions during Investigate.

## Manual and automatic entry

An employee report begins in New and goes to the selected team's lead for Review.

An automatic incident gets its team from the detection rule and enters Review directly. Editing the rule later does not reroute an existing investigation. Automatic incidents are not given a fabricated employee requester.

For a newly routed automatic case, the team lead normally owns quality assurance. If the lead participated as an investigator, an eligible independent security manager reviews the result instead. The case remains pending when no eligible independent reviewer is available. Legacy cases retain their existing ownership handling.

## Access responsibilities

| Role | Typical responsibilities and limits |
| --- | --- |
| Requester | Reports an incident, views their cases, participates in case discussion and reviews the outcome of their manual report. |
| Team lead | Reviews cases for their team, selects eligible investigators and performs automatic-case QA when eligible. |
| Assigned investigator | Investigates assigned cases and submits the written report. |
| Incident team member | Handles cases according to assignment and participant access; this role does not automatically grant raw security-monitoring access. |
| Cybersecurity team | Views monitoring events, alerts, the dashboard, detection rules and login policy under the applicable permissions. |
| Network team | Can view login access policy without automatically receiving cybersecurity-monitoring access. |
| Security manager | Maintains detection rules, incident teams and login access policy, with incident oversight and eligible independent QA responsibilities. |

Record visibility and stage actions are checked on the server. Team membership alone does not make all incidents visible to every team member.

## Collaboration and evidence

Users who can read an incident can discuss it and attach files or images through its chatter. This does not grant permission to edit incident fields or approve workflow steps.

The separate Upload evidence action follows its own stage and role restrictions. It is not the same permission as posting a chatter attachment. Attachment handling checks the related incident and prevents linking unrelated evidence across cases.

## Deletion and history

Internal users with access to an incident can delete it only while it is New or Rejected. Other incident states are protected. Deleting an early-stage report does not grant permission to delete original security events, detection alerts or protected workflow logs.

## Navigation

Incident Management is a single entry point. Search filters provide personal and team queues, including My Incidents and Assigned to Me. Monitoring and configuration functions appear according to the user's role.

[Back to the project overview](../README.md)
