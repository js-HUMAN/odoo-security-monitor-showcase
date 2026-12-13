# Verification and scope

## What is demonstrated

The portfolio captures the current local implementation of Security Monitor for Odoo 19. Screenshots are from the working application; the PDF was generated through the application's incident-report action. Records used for the presentation are synthetic.

## Implemented detection

| Detection | Behaviour | Boundary |
| --- | --- | --- |
| Failed-login threshold | Counts matching failed-login events in a configured time window, grouped by the chosen account/IP criteria. | Detection does not itself implement temporary account lockout. |
| Export record limit | Flags supported successful exports that exceed the configured source-record count, optionally limited to a model. | A detected export is not automatically prevented by this rule. |
| Out-of-hours activity | Evaluates supported activity against the fixed Working Hours of the linked employee. | Users without a usable fixed employee schedule are skipped. |

Enabled rules are evaluated by the event processor. Enabling a rule alone does not prove the background processor has run. Scheduled processing must be configured for the intended deployment.

## Verification approach

The private application includes Odoo model tests and browser checks. These exercise detection boundaries, repeat processing and grouping, team routing, access rules, attachments, incident stage ownership, written reports, dashboard dates and sorting.

The dashboard presentation checks exercise rendered severity badges, panel order, native list navigation, severity sorting, calendar periods and editable severity persistence. They compare behaviour in the working UI rather than treating a screenshot as proof of every permission rule.

On **13 December 2026**, all three focused presentation browser tests passed with zero failures or errors against the current implementation. This is a focused result, not a claim that the complete application suite was rerun for this documentation update.

Public material is checked separately for broken relative links, missing media and accidental inclusion of application source, configuration, credentials or private addon files. The application test code, test logs and environment configuration remain private.

No public CI badge, security certification or production reliability claim is implied by this showcase. The source and private dependencies are not distributed here, so this repository cannot independently run the application test suite.

## Operational boundaries

- Login capture records the supported credential-check outcome. A successful password check is not proof that MFA or the full session flow has completed.
- Successful CSV/XLSX export capture covers the implemented export paths, not every possible API, script or data-access mechanism.
- IP country estimates depend on configured GeoIP data. They are approximate and do not establish a person's physical location.
- Loopback and private IP addresses normally have no public-country estimate. Country restrictions must be configured with that behaviour and administrator recovery in mind.
- Out-of-hours detection relies on the employee link, company context and usable fixed schedule. It does not infer a schedule for a missing or flexible calendar.
- Related-detection grouping is specific to the implemented rules and grouping criteria. General correlation and risk scoring are outside the current scope.
- Public screenshots show example data, not measured false-positive rates, response-time improvements or production security outcomes.
- External email delivery, production deployment and broad performance benchmarking are not demonstrated by this repository.

## Configuration defaults

The presentation environment leaves login-policy enforcement and the scheduled event-processing job disabled. Rule configuration and the processor's execution are separate controls. The screenshots show saved records and configured features; they do not claim continuous unattended monitoring was enabled during capture.

## Dependencies and publication

The application uses Odoo 19, its HR employee schedules and an authorized private OI workflow dependency, `oi_workflow`. Installation requires the relevant software and permission to use it.

This repository is deliberately limited to presentation materials. It contains no OI addon distribution, private dependency download links, application source, database dump, login credentials or environment configuration. The existing private source repository is kept separate.

[Back to the project overview](../README.md)
