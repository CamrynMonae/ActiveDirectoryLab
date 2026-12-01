Active Directory Home Lab | Windows Server & PowerShell

Project Overview

This project demonstrates hands-on experience deploying and administering an Active Directory environment using Windows Server in a virtualized lab.

The purpose of this project was to understand how enterprise environments manage user identities, permissions, organizational structures, and security policies through centralized administration.

Technologies & Tools

* Microsoft Azure Virtual Machines
* Windows Server
* Active Directory Domain Services (AD DS)
* Active Directory Users and Computers (ADUC)
* Group Policy Management Console (GPMC)
* PowerShell

Lab Objectives

* Deploy and configure a Windows Server environment.
* Install Active Directory Domain Services.
* Promote Windows Server to a domain controller.
* Create and configure a domain.
* Create Organizational Units (OUs).
* Create and manage user accounts.
* Configure security groups.
* Apply Group Policy Objects.
* Practice PowerShell administration.

Lab Implementation

1. Windows Server Deployment

Deployed a Windows Server virtual machine in Microsoft Azure and configured the region, image, and VM specifications. <br/>
<img width="1440" height="900" alt="Screenshot 2026-08-14 at 12 04 33 PM" src="https://github.com/user-attachments/assets/17e2aa30-45bb-4058-946a-2138bb9143bf" />


<br />
<br />
Configured Virtual machine sizing and administrative access for the Windows Server environment.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/07da886f-6fb9-479e-b963-c58c4c602adb" />

<br />
<br />
Established remote connectivity to the virtual machine using Remote Desktop Protocol (RDP).  <br/>
<img width="1884" height="1104" alt="image" src="https://github.com/user-attachments/assets/8c2cbc19-ed9d-4e7c-8d2a-baa76c1736b0" />

<br />
<br />

2. Active Directory Domain Services

<br />
Installed the Active Directory Domain Services (AD DS) role through Server Manager to prepare Windows Server for domain controller deployment
<img width="1962" height="568" alt="image" src="https://github.com/user-attachments/assets/3c71f388-c8a8-4822-aa07-e4e1cbc0849d" />

<br />
<br />
Selected the AD DS server role and installed the required management tools and features
<img width="1536" height="446" alt="image" src="https://github.com/user-attachments/assets/4d3d4037-0f68-4409-9530-523822af8d24" />

<br />
<br />
Installed the Group Policy Management Console (GPMC) using PowerShell to enable centralized Group Policy administration.

<img width="693" height="477" alt="Screenshot 2026-08-15 at 12 18 52 PM" src="https://github.com/user-attachments/assets/3974f129-a1c2-40af-aed6-3795ac55e192" />


3. Domain Configuration

Configured the Active Directory domain:

* Domain name: Lab.local

  
Promoted the Windows Server instance to a domain controller by creating a new Active Directory forest using the domain name `Lab.local`. Configured the Directory Services Restore Mode (DSRM) password and completed the domain controller installation.

<img width="796" height="306" alt="image" src="https://github.com/user-attachments/assets/ab61f51e-73d7-4478-93be-a3f04bd19aa1" />
<br />
<br />
<img width="1816" height="1156" alt="image" src="https://github.com/user-attachments/assets/11fcceb6-8680-41cb-9e83-dae775c7a5b1" />

4. Organizational Unit Management

Created Organizational Units (OUs) through Active Directory Users and Computers (ADUC) to organize domain objects and establish a structured directory hierarchy. Also automated OU creation using PowerShell to streamline directory administration
<img width="1644" height="1110" alt="image" src="https://github.com/user-attachments/assets/d337cfff-714b-48d1-8120-342708d33390" />
<br />
<br />

<img width="1610" height="628" alt="image" src="https://github.com/user-attachments/assets/6817e8b7-4671-410c-be63-d7e28615e3a5" />
<br />
<br />
5. User & Group Management

Created test user accounts through Active Directory Users and Computers (ADUC) to practice account provisioning and identity management.
<br />
<br />
Created Active Directory security groups to organize users by department and support group-based access management.
<img width="1428" height="1036" alt="image" src="https://github.com/user-attachments/assets/4ceb383e-ad8d-4d1f-ab5e-fd726d2c09e4" />
<br />
<br />

Used PowerShell to automate security group creation and streamline directory administration

<img width="1976" height="1076" alt="image" src="https://github.com/user-attachments/assets/b76d0f5e-2b82-43c0-991c-26975225941e" />
<br />
<br />

Provisioned a test user account through Active Directory Users and Computers to practice manual account creation.

<img width="865" height="574" alt="Screenshot 2026-08-16 at 12 15 39 PM" src="https://github.com/user-attachments/assets/e2f7d362-6cd0-4ebd-8ddc-351a1e6ef7c7" />

<img width="898" height="766" alt="image" src="https://github.com/user-attachments/assets/9eb5f4dc-f672-42e4-a208-811253a1ddc9" />
<br />
<br />
Automated the provisioning of four departmental test user accounts using PowerShell, configuring user attributes, UPNs, and group memberships.

<img width="1994" height="1290" alt="image" src="https://github.com/user-attachments/assets/e766682a-0c19-4502-ba90-e8ba89695035" />


6. Group Policy Configuration

Configured and explored Group Policy settings for centralized security management.

Accessed Group Policy Management Console (GPMC) to create and configure Group Policy Objects.
<img width="2242" height="1142" alt="image" src="https://github.com/user-attachments/assets/7c2d1a67-afa2-447a-b946-39650f1a52f2" />

Created and linked a Group Policy Object (GPO) to the IT Organizational Unit to configure centralized security settings.
<img width="1004" height="538" alt="image" src="https://github.com/user-attachments/assets/9dfc3ecc-08c0-490c-8dda-f4d26c42bd79" />


Configured Group Policy settings to practice centralized security administration and endpoint restrictions.

<img width="1552" height="602" alt="image" src="https://github.com/user-attachments/assets/80c780d2-0ffb-4794-b44a-3b2676037e71" />

**Password Security:** Configured password length and complexity settings to strengthen account security. 
<img width="1566" height="548" alt="image" src="https://github.com/user-attachments/assets/ce73201f-0060-4330-86c5-2ce18d4c74f0" />

**Interactive Logon:** Configured a machine inactivity limit of 900 seconds (15 minutes).
<img width="1974" height="522" alt="image" src="https://github.com/user-attachments/assets/77d96e78-e1de-4ed5-b7c7-5fcecc9c364e" />

**Removable Storage:** Configured restrictions to deny access to removable storage devices.
<img width="2786" height="1378" alt="image" src="https://github.com/user-attachments/assets/9f98aa7a-9269-4f10-b04a-6c0db4bb1606" />


7. PowerShell Administration

Used Windows PowerShell and the Active Directory module to perform administrative tasks and automate common user account management operations.


**Administrative Tasks:**

- Created and managed Active Directory user accounts.
- Reset user passwords and configured account settings.
- Unlocked locked user accounts.
- Disabled user accounts to simulate employee offboarding.
- Generated reports to identify inactive user accounts.
- Automated repetitive administrative tasks using PowerShell scripts.
### PowerShell Commands & Administrative Tasks

The following PowerShell commands were used to perform common Active Directory administration tasks and manage user accounts.


| PowerShell Command | Purpose / What It Demonstrates |
|---|---|
| `Get-ADUser -Identity username` | Retrieves information for a specific Active Directory user. |
| `New-ADUser` | Creates new Active Directory user accounts. |
| `Set-ADAccountPassword` | Resets an existing user account password. |
| `Unlock-ADAccount -Identity username` | Unlocks a locked user account. |
| `Disable-ADAccount -Identity username` | Disables a user account. |
| `Get-ADUser -Filter *` | Retrieves user accounts for administrative review. |



Demonstrated manual user account maintenance by resetting passwords and unlocking locked accounts through Active Directory Users and Computers.
<img width="1216" height="506" alt="image" src="https://github.com/user-attachments/assets/2b8cd5dd-26ee-44ad-be40-92c6c8d5d6c4" />


Automated common account management operations using PowerShell, including password resets, account unlocking, and account deactivation

<img width="1350" height="884" alt="image" src="https://github.com/user-attachments/assets/dc55933f-1045-4cf0-99ef-46ed29e240b7" />
<img width="1480" height="1018" alt="image" src="https://github.com/user-attachments/assets/cf0d9b3b-f050-40b2-8038-e52a07e8e426" />
<img width="1384" height="894" alt="image" src="https://github.com/user-attachments/assets/2226e0c9-ffec-44aa-afa5-0bd0e849c70a" />


Demonstrated manual account deactivation through Active Directory Users and Computers to simulate employee offboarding.
<img width="1078" height="524" alt="image" src="https://github.com/user-attachments/assets/1267288f-ff75-4463-9820-8a644ad85e0a" />

Developed and executed a PowerShell reporting script to identify inactive Active Directory user accounts for administrative review.
<img width="2030" height="1370" alt="image" src="https://github.com/user-attachments/assets/bb7063a4-95ec-4531-8fbc-51928cbcbd9f" />



Security Concepts Demonstrated

* Identity and access management
* Centralized user administration
* Active Directory security group administration
* Password security
* Group Policy administration
* PowerShell automation
