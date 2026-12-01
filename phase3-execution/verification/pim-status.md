# Privileged Access and PIM Status

## Discovery finding

The project report identified five Global Administrators with standing
(permanent) role assignments.

## Planned remediation

The Phase 2 plan proposed moving all five Global Administrator
assignments to Privileged Identity Management (PIM)-eligible
assignments.

## Execution outcome

The PIM change was attempted through the Microsoft Entra admin centre
but could not be completed because of the tenant's reported state and
usage.

The project report states that all five Global Administrators therefore
remained as they were. The planned PIM migration was not completed.

## Retrospective verification

When records are available, review:

1.  Microsoft Entra role assignment records to confirm the current
    Global Administrator assignments.
2.  PIM role assignment records, if available, to establish whether any
    eligible assignments exist.
3.  Relevant Entra audit records for the attempted administrative
    operation and any reported failure details.
4.  The current authorised administrative record to confirm the number
    and business justification of standing assignments.

## Verification record

  Field                                       Value
  ------------------------------------------- ---------------
  Standing Global Administrators identified   5
  PIM-eligible assignments planned            5
  PIM migration reported completed            0
  Execution status                            Not completed
  Evidence collected                          No
  Verification status                         Pending

## Residual risk

Five Global Administrators retained standing access. The project report
identifies this as the principal outstanding privileged-access risk.

The report recommends moving administrators to eligible-only assignments
while retaining two emergency (break-glass) accounts as permanent
assignments. This is a recommendation for future remediation, not an
action completed during this project.

## Evidence limitation

No screenshots were captured during execution. The project report
identifies Entra role records and audit logs as possible retrospective
verification sources. These records have not yet been added to the
repository.
