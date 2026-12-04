# Active Directory Basics Lab

**Platform:** TryHackMe – Active Directory Basics  
**Date completed:** December 2026  
**Goal:** Gain hands-on familiarity with core Active Directory concepts and basic administration tasks in a domain environment.

## Overview
This lab introduced the fundamental components of Active Directory and walked through common administrative tasks such as managing Organizational Units (OUs), users, and delegation of control.

## Key Concepts Covered
- What Active Directory is and its role in managing users and devices
- Domains, Domain Controllers, and Organizational Units (OUs)
- Users, computers, and groups
- Protecting OUs from accidental deletion
- Delegation of control (e.g., granting password reset rights)
- Forests and domain trusts (high-level)

## What I Did
- Reviewed the existing Active Directory structure and compared it to an organizational chart
- Enabled Advanced Features and disabled accidental deletion protection to remove an unused OU
- Created and deleted user accounts to match the organizational chart
- Delegated password reset permissions over the Sales OU to a specific user (Phillip)
- Used PowerShell as the delegated user to reset another user’s password and force a password change at next logon
- Verified the delegation by logging in as the affected user

## Key Takeaways
- Organizational Units are the primary way to structure and apply policies/permissions in Active Directory
- Accidental deletion protection is enabled by default on OUs and must be disabled before an OU can be removed
- Delegation allows limited administrative rights (such as password resets) to be given to non-Domain Admins
- PowerShell can be used to perform account tasks when a user does not have access to the full Active Directory tools
- Proper documentation and verification are important when making changes to user accounts and permissions

## Tools Used
- Active Directory Users and Computers
- PowerShell (Set-ADAccountPassword, Set-ADUser)
- Remote Desktop (RDP)
- TryHackMe lab environment


---
*Part of my ongoing IT home labs and skills development.*
