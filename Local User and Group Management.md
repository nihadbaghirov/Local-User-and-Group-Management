# Local User and Group Management

## Lab Overview

This lab demonstrates how to inspect local security groups, review group
membership, and identify an access-denied error when attempting to
modify the **Administrators** group.

**Platform:** Windows\
**Tool:** Computer Management\
**Area:** Local Users and Groups\
**Focus:** Group membership and permissions troubleshooting

## Objectives

-   Open **Computer Management** and locate **Local Users and Groups**.
-   Review the built-in **Administrators** and **Users** groups.
-   Inspect the members of the **Administrators** group.
-   Recognize and document an **Access is denied** error when saving a
    group-membership change.

## Practical Work

### 1. Locate the local groups

1.  Open **Computer Management**.
2.  Expand **System Tools**.
3.  Expand **Local Users and Groups**.
4.  Select **Groups**.
5.  Review the available groups, including **Administrators** and
    **Users**.

![Local groups in Computer
Management](images/01-local-users-and-groups.png)

### 2. Review Administrators group membership

1.  Double-click **Administrators**.
2.  Review the accounts listed under **Members**.
3.  Confirm which user and administrator accounts are members of this
    group.

Members of the Administrators group have elevated administrative
permissions on the computer or, in a domain environment, the relevant
computer/domain context.

![Administrators group members](images/02-administrators-members.png)

### 3. Identify the access-denied error

During an attempt to save a change to the Administrators group
membership, Windows displayed:

> The following error occurred while attempting to save properties for
> group Administrators on computer HR-PC01: Access is denied.

![Access denied while saving group
properties](images/03-access-denied.png)

This screenshot documents the failed save operation. It does not, by
itself, establish the exact cause of the denial.

## Troubleshooting Notes

When a group-membership change fails with **Access is denied**, check
the following:

1.  **Verify the signed-in account:** Confirm that the account has
    permission to manage local group membership.
2.  **Run the management console with elevation:** Close Computer
    Management, then open it using **Run as administrator** with an
    authorized administrator account.
3.  **Check the computer context:** Confirm that the change is being
    made on the intended computer.
4.  **Check domain or organizational restrictions:** In a domain-managed
    environment, Group Policy or other organization-level controls may
    affect local group membership.
5.  **Retry and verify:** After correcting the permission or
    management-context issue, retry the change and reopen the group
    properties to confirm the membership.

> **Important:** Do not add accounts to the Administrators group unless
> elevated access is required and approved. Administrator membership
> grants broad control over the system.

## Key Learning Points

-   Windows uses local groups to assign permissions to sets of user
    accounts.
-   The **Administrators** group provides elevated administrative
    access.
-   The **Users** group is intended for standard user access with more
    limited permissions.
-   Being able to view a group's properties does not necessarily mean
    the signed-in account is authorized to change its membership.
-   An **Access is denied** message should be investigated rather than
    bypassed.

## Lab Result

The local groups and Administrators group membership were successfully
inspected. An attempt to save a group-membership change produced an
**Access is denied** error. The screenshots record the observation; the
underlying cause and successful resolution have not been confirmed in
this lab evidence.

## Evidence

Store the screenshots in an `images` folder in the same repository
location as this Markdown file, using these filenames:

``` text
images/
├── 01-local-users-and-groups.png
├── 02-administrators-members.png
└── 03-access-denied.png
```
