# Screenshots and Evidence

## Execution evidence status

No screenshots were captured during the Phase 3 execution of the Microsoft 365 Governance Audit. This is a documentation limitation of the project.

Do not represent screenshots captured after the remediation as if they were taken during execution. Any evidence collected retrospectively must be labelled with its actual collection date and must be distinguished from contemporaneous execution evidence.

## Evidence storage

Use this folder for relevant screenshots and supporting evidence when available. Keep evidence organised by workstream and change ID.

Suggested structure:

```text
screenshots/
├── README.md
├── teams/
├── mailboxes/
├── guests/
└── privileged-access/
```

## Evidence to retain

Where available and appropriate, retain:

- Microsoft 365, Teams, SharePoint, Exchange, or Entra admin centre screenshots showing the relevant configuration or current state.
- Microsoft Purview or Entra audit-log exports that record the relevant activity.
- Before-and-after inventory exports, where available.
- Supporting records for approvals or owner confirmations, with sensitive information redacted where necessary.

## Evidence labelling

For every evidence item, record:

| Field | Description |
|---|---|
| Evidence ID | A unique identifier, such as `EV-TEAMS-001`. |
| Related change | The corresponding change ID from `change-log.csv`, if applicable. |
| Workstream | Teams, mailboxes, guests, or privileged access. |
| Source | The Microsoft 365 portal, audit log, or report from which it came. |
| Collection date | The actual date the evidence was collected. |
| Description | What the evidence demonstrates, without overstating its meaning. |
| Status | Contemporaneous execution evidence or retrospective verification. |

## Security and privacy

- Redact passwords, access tokens, personal contact details, and other unnecessary sensitive information.
- Do not publish confidential tenant data or identifiable user information in a public repository.
- Use synthetic examples in public documentation where a real identifier is not essential.
- Store unredacted evidence only in an appropriately access-controlled location.

## Verification caution

A current-state screenshot can help confirm what is configured now, but it does not by itself prove when or by whom a change was made. Use audit logs and other supporting records where available. If evidence cannot be obtained, leave the verification status as pending rather than implying that it has been verified.

## Current project limitation

At the time this documentation was prepared, no execution screenshots had been captured or added to this repository. Retrospective verification sources may include Microsoft 365 audit logs and current Teams, guest, mailbox, and user lists, but these should only be marked as collected after they have actually been obtained and reviewed.
