# Phase 3 Verification

## Purpose

This folder describes how the Phase 3 execution outcomes can be checked
retrospectively. It is a verification guide, not evidence that the
checks have already been performed.

The project report states that execution screenshots were not captured.
It identifies administrative audit logs and current team, guest and
mailbox/user lists as possible verification sources. Those records had
not yet been added to the repository at the time of reporting.

## Verification status

All verification activities below should remain **Pending** until the
relevant record has been collected and reviewed.

  -----------------------------------------------------------------------
  Workstream        Reported outcome  Suggested         Current evidence
                                      verification      status
                                      source            
  ----------------- ----------------- ----------------- -----------------
  Teams             4 archived, 5     Teams admin       Not yet collected
                    deleted, 3        centre team list; 
                    retained          relevant          
                                      Microsoft 365     
                                      audit records;    
                                      SharePoint site   
                                      records where     
                                      available         

  Inactive users    17 processed; 1   Microsoft 365     Not yet collected
  and licences      account           user list;        
                    outstanding       licence           
                                      assignments;      
                                      Exchange mailbox  
                                      records; audit    
                                      logs              

  Guest access      4 guest accounts  Microsoft Entra   Not yet collected
                    removed           guest-user list;  
                                      Entra audit logs  

  Privileged access PIM migration for Entra role        Not yet collected
                    5 Global          assignments and   
                    Administrators    PIM records       
                    not completed                       
  -----------------------------------------------------------------------

## Handling verification records

-   Capture the date and time when each record is obtained.
-   Record the administrative portal or report from which it came.
-   Preserve relevant exports without altering the original.
-   Remove or redact personal and tenant-sensitive information before
    publishing evidence in a public repository.
-   Do not label an action independently verified until the supporting
    record has been reviewed.
-   Do not create retrospective screenshots or imply that screenshots
    were captured during execution.

## Related files

-   `teams-verification.md`
-   `mailbox-verification.md`
-   `guest-verification.md`
-   `pim-status.md`
