# Outstanding Items and Follow-up Actions

## Overview

This document records the remediation actions that remained unresolved
and the governance improvements recommended for a subsequent
implementation cycle, as reported at the close of the Microsoft 365
Governance Audit and Remediation project on 30 November 2026.

It distinguishes outstanding remediation from controls that were not
included in the current execution cycle.

## 1. Outstanding remediation actions

  -----------------------------------------------------------------------
  ID                Item              Description       Status
  ----------------- ----------------- ----------------- -----------------
  OUT-001           Inactive-user     Resolve the       Outstanding
                    removal           failed removal of 
                                      the remaining     
                                      inactive account, 
                                      Austin Joe.       

  OUT-002           Shared-mailbox    Confirm whether   Confirmation
                    conversion        the mailboxes for required
                                      the 17 processed  
                                      inactive users    
                                      were successfully 
                                      converted to      
                                      shared mailboxes. 

  OUT-003           Privileged access Complete the      Not completed
                                      planned migration 
                                      of five standing  
                                      Global            
                                      Administrator     
                                      assignments to    
                                      PIM-eligible      
                                      assignments.      

  OUT-004           Evidence          Obtain relevant   Pending
                    collection        administrative    
                                      audit logs and    
                                      current team,     
                                      guest and         
                                      mailbox/user      
                                      lists for         
                                      retrospective     
                                      verification,     
                                      where available.  
  -----------------------------------------------------------------------

## 2. Future governance improvements

The following controls were identified as recommendations for a
subsequent cycle. They were not implemented during this project.

  -----------------------------------------------------------------------
  ID                      Recommended control     Purpose
  ----------------------- ----------------------- -----------------------
  FUT-001                 Sensitivity labels      Improve the
                                                  classification and
                                                  protection of
                                                  organisational
                                                  information.

  FUT-002                 Group creation          Restrict Microsoft 365
                          restrictions            group creation to an
                                                  approved Team-Creators
                                                  group.

  FUT-003                 Group expiration policy Configure a 365-day
                                                  group expiration
                                                  policy.

  FUT-004                 Quarterly guest access  Periodically review
                          reviews                 external-user access.

  FUT-005                 Teams Data Loss         Help protect sensitive
                          Prevention (DLP)        information, including
                                                  card numbers and
                                                  personal data.

  FUT-006                 Global Administrator    Generate an alert when
                          assignment alerts       a Global Administrator
                                                  role is assigned.
  -----------------------------------------------------------------------

## 3. Privileged-access risk

Five Global Administrators retained permanent assignments because the
planned PIM remediation could not be completed.

This remains an identified governance risk. The project report
recommends moving the administrators to eligible-only assignments while
retaining two emergency (break-glass) accounts as permanent assignments.

## 4. Evidence limitations

Screenshots were not captured during execution.

The project report identifies administrative audit logs and current
team, guest and mailbox/user lists as possible sources for retrospective
verification. These records had not yet been added to the project
repository at the time of reporting.

Evidence should only be marked as collected or verified after the
relevant records have been obtained and reviewed.

## 5. Closure note

The project delivered improvements in Teams management, guest access and
inactive-user cleanup. However, one inactive-user removal remained
outstanding, shared-mailbox conversion required confirmation, and the
privileged-access remediation was not completed.

The future governance controls listed above remain recommendations for
subsequent work.

**Project:** Microsoft 365 Governance Audit and Remediation\
**Tenant:** Christtech\
**Reporting date:** 30 November 2026\
**Phase:** 3 --- Execution
