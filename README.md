# IT-Help-Desk-Home-Lab

🖥️ **Help Desk Home Lab**

A hands-on IT help desk simulation lab built using virtualization. This project demonstrates core help desk skills including setting up a Windows Server domain environment, managing Active Directory (users, OUs, groups, GPOs, and permissions), and resolving support tickets.

---

📋 **Table of Contents**

* [Lab Overview](#lab-overview)
* [Environment Setup](#environment-setup)
* [Part 1: Windows Server & Domain Controller Setup](#part-1--windows-server--domain-controller-setup)
* [Part 2: Client VM Setup](#part-2--client-vm-setup)
* [Part 3: Organizational Units, Groups, Permissions & Group Policy](#part-3--organizational-units-groups-permissions--group-policy)
* [Part 4: osTicket Installation & Configuration](#part-4--osticket-installation--configuration)
* [Part 5: Help Desk Ticket Simulation](#part-5--help-desk-ticket-simulation)
* [Skills Demonstrated](#skills-demonstrated)




---

## Lab Overview

| Component | Details |
|-----------|---------|
| Hypervisor | VirtualBox|
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Domain Name | mylab.local |
| Ticketing System | osTicket  |



---

## Environment Setup

**Virtual Machines:**
- **VM 1 – Domain Controller:** Runs Windows Server, hosts Active Directory Domain Services (AD DS) and DNS
- **VM 2 – Client Machine:** Joined to the domain, used to simulate an end-user workstation

Both VMs are connected on an internal/host-only network so they can communicate with each other.

---

## Part 1 – Windows Server & Domain Controller Setup

### Install Windows Server
1. Created a new VM and performed a clean installation of Windows Server 2022
2. Set a static IP address on the server's network adapter to ensure stable DNS services
3. Renamed the server (e.g. `DC01`) for easy identification


<img width="528" height="279" alt="image" src="https://github.com/user-attachments/assets/ce287893-fa9d-4675-8847-3221bc44421c" />



### Promote to Domain Controller
1. Opened **Server Manager → Add Roles and Features**
2. Installed the **Active Directory Domain Services (AD DS)** role
3. After installation, clicked **Promote this server to a domain controller**
4. Selected **Add a new forest** and entered the domain name (e.g. `mylab.local`)
5. Set the Directory Services Restore Mode (DSRM) password
6. Completed the wizard — the server rebooted and became the domain controller

   <img width="492" height="358" alt="image" src="https://github.com/user-attachments/assets/21fa0fe5-5356-4f8d-b176-237a851cac85" />




### Create a User Account in Active Directory
1. Opened **Active Directory Users and Computers (ADUC)**
2. Navigated to the appropriate Organizational Unit (OU)
3. Created a new user account (e.g. `jdoe` / John Doe)
4. Set an initial password and configured account options


 <img width="285" height="241" alt="image" src="https://github.com/user-attachments/assets/8377a9a7-1a2a-43c5-9638-5afaf9e79977" />


---

## Part 2 – Client VM Setup

1. Performed a clean installation of Windows 11 on the second VM
2. Configured the network adapter settings to the Internal Network and pointed the DNS to the Domain Controller's IP.
3. Joined the machine to the domain:
   - **Settings → System → About → Rename this PC (Advanced)**
   - Entered the domain name and authenticated with domain admin credentials
4. Rebooted the machine and successfully logged in as the domain user (`mylab\jdoe`)
<img width="182" height="96" alt="image" src="https://github.com/user-attachments/assets/849c212f-8733-47e3-87c3-8d4b253f9b7f" />

---

## Part 3 – Organizational Units, Groups, Permissions & Group Policy
 
Built out the domain with real-world AD administration practices: OU structure, group-based access control, NTFS permissions on a shared resource, and a Group Policy Object.
 
**OU Structure:** Created a top-level OU (`MyLab-HQ`) with sub-OUs nested inside for organization:
 
```
mylab.local
└── MyLab-HQ
    ├── Users
    ├── Computers
    ├── Groups
    └── IT
```
 
**Test Users** — created in `MyLab-HQ\Users`: `jdoe` (John Doe), `jsmith` (John Smith), `tlee` (Tom Lee), `mbrown` (Mike Brown)
 
**Security Group:** Created `IT-Support` (Global, Security) in `MyLab-HQ\Groups` and added `jdoe` and `tlee` as members — permissioning the group instead of individual users.
 
**Shared Folder & NTFS Permissions:** Created `C:\Shares\IT-Docs` on `DC01`, shared it with `Everyone: Read` at the share level, then locked it down on the **Security (NTFS)** tab — granted `IT-Support` **Modify** and removed the default `Users` group. Verified by logging into the client as `mbrown` (access denied) and as `jdoe` (access granted).
 
**Group Policy Object:** Created `IT-Desktop-Lockdown`, linked to `MyLab-HQ`, under:
```
User Configuration → Administrative Templates → Desktop → Desktop → Desktop Wallpaper
```
Set to Enabled with a specified wallpaper path. Verified with `gpupdate /force` on the client — background changed and the option to change it was greyed out.
 
**Why it matters:** GPOs link to OUs, so the OU structure is a prerequisite. Group-based permissions scale better than per-user permissions. Keeping share permissions loose and letting NTFS do the real restricting is standard practice.



## Part 4 – osTicket Installation & Configuration

1. Installed XAMPP on the Domain Controller to to host the ticketing platform and its database.
2. Modified the php.ini configuration to enable the necessary extensions for osTicket to run.
3. Created the back-end database (osticket_db) and configured administrative access.
4. Deployed the osTicket files and completed the web-based installation wizard.

   <img width="530" height="286" alt="image" src="https://github.com/user-attachments/assets/3fde008b-9557-4b48-b4de-23ae9e94b194" />


---

## Part 5 – Help Desk Ticket Simulation



1. Logged into the osTicket end-user portal from the Client VM as jdoe and submitted a support request for a simulated technical issue.
2.  Accessed the Staff Control Panel on the Domain Controller to view the incoming ticket, assign a priority level (Emergency/High), and set a Department (Support).
3. Utilized the internal "Thread" system to communicate between the IT staff and the end-user, simulating a real-world support interaction.
4.  Performed administrative tasks on the Domain Controller (such as password resets or account unlocking) to resolve the simulated user's issue.
5. Successfully closed the ticket after verifying the fix, documenting the resolution steps for future reference in the system's internal logs.


### 🎫 Ticket #001 – User Unable to Log In

**Reported Issue:**  
User John Doe (`jdoe`) reported that he cant remember his account details and is unable to log into his account.

<img width="545" height="175" alt="image" src="https://github.com/user-attachments/assets/7325ebb0-7d93-4120-85be-c4128e8e1001" />


**Troubleshooting Steps:**
1. Received and reviewed the support ticket
2. Logged into the Domain Controller with admin credentials
3. Opened **Active Directory Users and Computers (ADUC)**
4. Located the user account `jdoe`

   <img width="628" height="424" alt="image" src="https://github.com/user-attachments/assets/de740fa5-bf1e-4a57-afad-b2518ed5387e" />


**Resolution:**
1. Right-clicked the user account → **Reset Password**
2. Entered a new temporary password
3. Checked **"User must change password at next logon"**
4. Confirmed the account was not locked out
5. Notified the user of their temporary credentials
6. User successfully logged in and set a new password

**Ticket Status:** ✅ Resolved

<img width="493" height="346" alt="image" src="https://github.com/user-attachments/assets/773405f8-3b98-475f-9364-027c907b3536" />


<img width="618" height="223" alt="image" src="https://github.com/user-attachments/assets/88015b38-020b-4fe6-bdf1-d0a6c5dbbc9a" />


---

## Skills Demonstrated

- Virtualization and VM configuration
- Windows Server installation and configuration
- Active Directory Domain Services (AD DS) setup
- Promoting a server to a Domain Controller
- Domain user and OU management
- Joining a client workstation to a domain
- Password reset and account management in ADUC
- Organizational Unit (OU) design and nesting
- Security group creation and group-based access control
- NTFS and share-level permission configuration
- Group Policy Object (GPO) creation, linking, and configuration
- Help desk ticket intake, troubleshooting, and resolution
