# Active Directory Home Lab

## Project Overview

A practical home lab using Windows Server 2022 and Active Directory Domain Services to simulate employee account and access management tasks.

## Practical Tasks

### Creating employee accounts

Successful installation of Active Directory Domain Services (AD DS) on Windows Server 2022.

![Active Directory lab screenshot 1](screenshots/01-active-directory.png)

Reviewed the Active Directory Domain Services configuration for the new helpdesk.test domain before promoting AD-Server01 to a domain controller.

![Active Directory lab screenshot 2](screenshots/02-active-directory.png)

Verified the successful installation of Active Directory Domain Services and DNS on AD-Server01.

![Active Directory lab screenshot 3](screenshots/03-active-directory.png)

Verified the successful creation of the helpdesk.test domain using Active Directory Users and Computers.

![Active Directory lab screenshot 4](screenshots/04-active-directory.png)

Verified that AD-Server01 was successfully promoted to a domain controller within the helpdesk.test domain.

![Active Directory lab screenshot 5](screenshots/05-active-directory.png)

Creating a new employee account in Active Directory for Sarah Mitchell

![Active Directory lab screenshot 6](screenshots/06-active-directory.png)

Configuring a temporary password and requiring the employee to change it at their first login.

![Active Directory lab screenshot 7](screenshots/07-active-directory.png)

Successfully created and verified two employee accounts within the helpdesk.test Active Directory domain.

![Active Directory lab screenshot 8](screenshots/08-active-directory.png)

### Resetting passwords

Scenario: James Carter has forgotten his password and contacted the IT Help Desk for assistance.

Locating the employee's account in Active Directory to initiate a password reset.

![Active Directory lab screenshot 9](screenshots/09-active-directory.png)

Resetting the employee's forgotten password and enforcing a password change at the next login.

![Active Directory lab screenshot 10](screenshots/10-active-directory.png)

Successfully reset James Carter's password using Active Directory Users and Computers.

![Active Directory lab screenshot 11](screenshots/11-active-directory.png)

### Unlocking employee accounts

Scenario: James Carter has entered her password incorrectly several times, causing her account to become locked. She contacts the IT Help Desk for assistance.

Configured an Active Directory account lockout policy to lock user accounts after three failed login attempts for 10 minutes.

![Active Directory lab screenshot 12](screenshots/12-active-directory.png)

Applied the updated account lockout policy using the gpupdate /force command.

![Active Directory lab screenshot 13](screenshots/13-active-directory.png)

Simulated an employee account lockout by entering incorrect passwords and verified that the account lockout policy worked successfully.

![Active Directory lab screenshot 14](screenshots/14-active-directory.png)

Simulated multiple failed login attempts and verified that James Carter’s account was locked in Active Directory according to the configured account lockout policy.

![Active Directory lab screenshot 15](screenshots/15-active-directory.png)

Successfully unlocked James Carter's account through Active Directory Users and Computers and verified that the account was no longer locked.

![Active Directory lab screenshot 16](screenshots/16-active-directory.png)

### Creating security groups

Created a global security group named HR-Staff in Active Directory to manage access to Human Resources departmental resources.

![Active Directory lab screenshot 17](screenshots/17-active-directory.png)

Added James Carter to the HR-Staff security group in Active Directory and verified his group membership.

![Active Directory lab screenshot 18](screenshots/18-active-directory.png)

### Managing permissions

Configured NTFS folder permissions for HR-Confidential by disabling inheritance, removing general user access and granting Modify permissions to the HR-Staff security group.

![Active Directory lab screenshot 19](screenshots/19-active-directory.png)

Verified effective NTFS permissions for James Carter, confirming that HR-Staff members can read, create and modify files without having full administrative control.

![Active Directory lab screenshot 20](screenshots/20-active-directory.png)

Verified that Sarah Mitchell, a non-HR user, has no effective NTFS permissions to read, modify or access the HR-Confidential folder.

![Active Directory lab screenshot 21](screenshots/21-active-directory.png)
