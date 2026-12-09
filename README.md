# Active Director Domain Services Windows Server 2025 Lab

**Project Overview**

This project involved building and configuring a virtualized Windows domain environment using Windows Server 2025 and Active Directory Domain Services (AD DS).

I configured a Windows Server 2025 machine as a Domain Controller and connected two Windows 11 Pro virtual machines to the domain. I then created Organizational Units (OUs), managed domain user accounts, configured security groups, and established a shared network folder with access for designated users.

The goal of this lab was to gain hands-on experience with Active Directory administration, centralized user management, and basic network resource access control in a Windows domain environment.

**Technologies & Tools Used**

Windows Server 2025

Windows 11 Pro

Active Directory Domain Services (AD DS)

VMware Workstation

Organizational Units (OUs)

Active Directory Users and Computers (ADUC)

Security Groups

Shared Network Folders

Network Drive Mapping


**Lab Environment**

**1 Windows Server 2025 VM:** Configured as the Domain Controller.

**2 Windows 11 Pro VMs:** Joined to the Active Directory domain as client machines.


**Project Implementation**

**1. Windows Server 2025 Domain Controller Setup**

Installed and configured Windows Server 2025 in VMware Workstation.

Installed the Active Directory Domain Services (AD DS) role.

Promoted the Windows Server 2025 machine to a Domain Controller.

Established a centralized Windows domain environment.

**2. Windows 11 Domain Integration**

Created two Windows 11 Pro virtual machines.

Joined both client machines to the Active Directory domain.

Verified domain connectivity and established communication with the Domain Controller.

**3. Organizational Unit (OU) Creation**

Created four Organizational Units within Active Directory to represent different departments:

HR

Tech

Quality Assurance

Sales

Created two domain user accounts within each Organizational Unit, for a total of eight users.

Each user account was configured with a password to allow domain authentication.

**4. Security Group Configuration**

Created a security group within the Tech Organizational Unit.

Added the two Tech department users (T1 and T2) to the security group.

Used group membership to organize users for centralized access management.

**5. Shared Folder & Network Drive Configuration**

Created a shared folder named Tech on the Windows Server 2025 machine.

Configured the folder as a network share.

Configured access permissions for the Tech security group.

Mapped the shared folder as a network drive for the designated Tech users (T1 and T2).

This allowed authorized Tech department users to access shared network resources through their domain accounts.


**Skills Demonstrated**

Through this project, I gained hands-on experience with:

Windows Server 2025 administration

Active Directory Domain Services (AD DS)

Domain Controller configuration

Joining Windows client machines to a domain

Creating and managing Organizational Units

Creating and managing domain user accounts

Password configuration and account management

Active Directory security group management

Shared folder and network share configuration

Network drive mapping

Managing access to shared network resources


**Project Outcome**

Successfully built a functional Active Directory domain environment with a Windows Server 2025 Domain Controller and two Windows 11 Pro client machines.

Configured departmental Organizational Units, created and managed domain user accounts, established a Tech security group, and configured a shared network drive for designated department users.

This project provided practical experience with Windows domain administration and centralized user and resource management.
