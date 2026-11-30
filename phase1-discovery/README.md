# Phase 1 - Discovery & Assessment
Table of Contents
Purpose
Scope
Data Collection Methodology
Discovery Objectives
Risk Categories Assessed
Deliverables
Dashboard & Reporting
Success Criteria
Key Outcome
## Purpose

The Discovery & Assessment phase establishes a governance baseline for the Microsoft 365 tenant. The objective is to identify security, compliance, operational, and governance risks before remediation activities begin.

This phase focuses on gathering evidence from Microsoft Entra ID, Exchange Online, Microsoft Teams, and associated Microsoft 365 services to understand the current state of the environment.

The outputs generated during this phase serve as the foundation for risk assessment, remediation planning, and audit evidence.

---

## Scope

The assessment covered the following governance domains:

### Identity Governance
- User account inventory
- Guest account inventory
- Privileged role assignments
- Privileged Identity Management (PIM) configuration
- Administrative role usage

### Collaboration Governance
- Microsoft Teams inventory
- Team ownership validation
- Guest membership review
- Team lifecycle assessment
- Inactive collaboration spaces

### Messaging Governance
- Shared mailbox inventory
- Mailbox delegate permissions
- Mailbox ownership validation
- Mailbox utilization review

### Licensing Governance
- License allocation analysis
- License consumption trends
- Unused license identification
- Cost optimization opportunities

### Application Governance
- Enterprise applications
- App registrations
- Consent permissions
- High-risk application review

---

## Data Collection Methodology

Data was collected using Microsoft Graph, Microsoft 365 administrative portals, PowerShell scripts, and native reporting capabilities.

The data collection process focused on obtaining:

- Tenant-wide visibility
- Accurate governance metrics
- Risk indicators
- Compliance-related evidence
- Operational ownership information

All collected data was exported into structured datasets for further analysis.

---

## Discovery Objectives

The assessment sought to answer the following governance questions:

### Privileged Access

- Who has administrative access?
- Are privileged roles permanently assigned?
- Is Privileged Identity Management being used effectively?
- Are least-privilege principles being followed?

### Teams Governance

- Do all Teams have active owners?
- Are inactive Teams being retained unnecessarily?
- Are guest users appropriately governed?
- Are naming and ownership standards being followed?

### Guest Access

- Which guests have not signed in recently?
- Are guest accounts tied to valid business sponsors?
- Are guest lifecycle reviews being performed?

### Mailbox Governance

- Are shared mailboxes appropriately managed?
- Are mailbox permissions excessive?
- Are there orphaned mailboxes requiring review?

### Application Governance

- Which applications have elevated permissions?
- Are application owners assigned?
- Do legacy applications still require access?

---

## Risk Categories Assessed

The discovery process evaluated risks across the following categories:

| Risk Category | Description |
|--------------|-------------|
| Critical | Significant security or compliance exposure requiring immediate remediation |
| High | Material governance weakness with elevated risk |
| Medium | Control deficiency with moderate impact |
| Low | Administrative or optimization opportunity |

---

## Deliverables

The following outputs were generated during this phase:

### Teams Inventory

`exports/teams.csv`

Contains:
- Team Name
- Team Owners
- Membership Counts
- Guest Counts
- Activity Indicators
- Risk Ratings

### Guest Access Inventory

`exports/guests.csv`

Contains:
- Guest Users
- Creation Dates
- Last Sign-In Dates
- Sponsoring Teams
- Recommended Actions

### Mailbox Inventory

`exports/mailboxes.csv`

Contains:
- Mailbox Types
- Delegate Assignments
- Mailbox Utilization
- Governance Risk Indicators

### License Inventory

`exports/licences.csv`

Contains:
- Assigned Licenses
- Available Licenses
- Utilization Metrics
- Optimization Opportunities

### Privileged Access Review

`exports/pim-role-assignments.csv`

Contains:
- Administrative Roles
- Eligible Assignments
- Permanent Assignments
- Activation Requirements

### Application Inventory

`exports/app-registrations.csv`

Contains:
- Application Registrations
- Owners
- Permission Types
- Risk Classification

---

## Dashboard & Reporting

A consolidated governance dashboard was created to visualize:

- Administrative role assignments
- Guest user populations
- Team ownership status
- Mailbox governance risks
- License utilization
- Application registration risks

Dashboard outputs are located in:

`dashboard/`

---

## Success Criteria

The Discovery & Assessment phase is considered successful when:

- A complete governance baseline is established.
- High-risk governance issues are identified.
- Supporting evidence is collected.
- Data quality has been validated.
- Findings can be prioritized for remediation planning.

---

## Key Outcome

The outputs from this phase provide a comprehensive view of the Microsoft 365 environment and form the basis for the remediation activities documented in Phase 2 and Phase 3 of this project.
