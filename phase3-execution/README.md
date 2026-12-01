# Phase 3 -- Execution

## Overview

This folder documents the execution stage of the Microsoft 365
Governance Audit and Remediation project carried out for Christtech. The
work covered Microsoft Teams, SharePoint, Exchange Online and Microsoft
Entra ID in the production tenant during November 2026.

The execution activities and outcomes recorded here are based on the
project report dated **30 November 2026**. This repository is project
documentation; it is not a live administration guide.

## Execution summary

  -----------------------------------------------------------------------
  Workstream              Planned activity        Recorded outcome
  ----------------------- ----------------------- -----------------------
  Microsoft Teams         Archive 4 teams, delete Completed as recorded:
                          5 teams and retain 3    4 archived, 5 deleted
                                                  with associated
                                                  SharePoint sites, 3
                                                  retained

  Guest access            Remove 4 B2B guest      Completed: 4 guest
                          accounts after owner    accounts removed
                          confirmation            

  Inactive users and      Address 18 inactive     17 users removed;
  mailboxes               users, convert          Austin Joe remained
                          mailboxes to shared and outstanding.
                          remove licences         Shared-mailbox
                                                  conversion requires
                                                  confirmation

  Privileged access       Move 5 standing Global  Not completed; all 5
                          Administrators to       standing assignments
                          PIM-eligible            remained
                          assignments             
  -----------------------------------------------------------------------
 ```mermaid
flowchart TD
    A["Phase 1: Discovery"] --> B["Phase 2: Remediation Planning"]
    B --> C["Phase 3: Execution"]

    C --> D["Microsoft Teams"]
    C --> E["Inactive Users and Mailboxes"]
    C --> F["Guest Access"]
    C --> G["Privileged Access (PIM)"]

    D --> H["4 Archived, 5 Deleted, 3 Retained"]
    E --> I["17 Completed, 1 Outstanding"]
    F --> J["4 Guest Accounts Removed"]
    G --> K["PIM Not Completed; 5 Standing Admins Remain"]

    H --> L["Verification and Evidence Review"]
    I --> L
    J --> L
    K --> L

    L --> M["Outstanding Actions and Recommendations"]
    M --> N["Future Governance Improvements"]
```
## Key results

-   Active Teams reduced from 12 to 3, with 4 archived and 5 deleted.
-   Guest accounts reduced from 4 to 0.
-   17 of 18 identified inactive users were removed; one account (Austin
    Joe) remained unresolved.
-   The planned PIM migration was not completed.
-   The report recorded SharePoint storage changing from 20.25 GB to
    21.26 GB while activity was still running.
-   Estimated licence savings were **\$119 per month / \$1,428 per
    year**, based on an assumed licence cost of \$7 per user per month
    and 17 licences.

## Outstanding items and limitations

1.  Resolve the outstanding inactive account for Austin Joe.
2.  Confirm the shared-mailbox conversion status for the affected
    mailboxes.
3.  Reassess and complete the planned PIM migration when tenant
    conditions permit.
4.  Collect retrospective verification evidence where available, such as
    relevant audit logs and current Teams, guest and user lists.

Execution screenshots were not captured at the time. The verification
documents therefore distinguish recorded outcomes from evidence that is
still pending; they do not claim that verification evidence has already
been collected.

## Controls deferred from this cycle

The following items were not implemented during this execution cycle:

-   Sensitivity labels.
-   Restriction of Team creation to an approved group.
-   365-day group expiration.
-   Quarterly guest access reviews.
-   Teams Data Loss Prevention (DLP).
-   Alerts for new Global Administrator assignments.

These remain recommendations for a subsequent governance cycle.

## Files in this folder

-   [`Phase-3-Execution-Documentation.docx`](Phase-3-Execution-Documentation.docx)
    -- detailed execution report.
-   [`change-log.csv`](change-log.csv) -- change log for the recorded
    activities.
-   [`outstanding-items.md`](outstanding-items.md) -- unresolved items,
    deferred controls and recommendations.
-   [`verification/`](verification/) -- workstream verification notes
    and evidence status.
-   [`screenshots/`](screenshots/) -- evidence guidance and
    documentation of the screenshot limitation.

## Governance and assurance note

The SOC 2 control references in the project materials are indicative
mappings only and should be validated with the organisation's auditor or
assurance adviser. A planned or attempted activity is not represented as
completed where the project report records otherwise.

## Project status

Phase 3 execution is documented, with outstanding follow-up actions and
verification evidence clearly identified. This folder should be updated
only when additional evidence is obtained or an outstanding item is
formally resolved.
