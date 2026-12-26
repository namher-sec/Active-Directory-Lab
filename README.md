<div align="center">

  <img src="images/ad-lab-banner.png" width="100%" alt="Active Directory Home Lab Pixel Art Banner">

  <p>
    <strong>Windows Server 2022 | Identity & Access Management | Network Security</strong>
  </p>

</div>

A hands-on enterprise Active Directory lab built to simulate real-world identity and access management, core network services (DNS & DHCP), endpoint domain joining, security auditing, and Group Policy (GPO) hardening.

---

## Lab Architecture & Environment

* **Hypervisor:** QEMU / KVM (`Q35 + ICH9`)
* **Domain:** `int.adlab.com` (NetBIOS: `ADLAB`)
* **Subnet:** `192.168.122.0/24`

| Hostname | Operating System | Role | IP Address | Specs |
| :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server 2022 Standard | Domain Controller, AD DS, DNS, DHCP | `192.168.122.30` (Static) | 2 vCPU, 4 GB RAM, 60 GB Disk |
| **`pc01`** | Windows 10 Pro (22H2) | Domain-Joined Client / Endpoint | `192.168.122.35` – `.70` (DHCP) | 2 vCPU, 4 GB RAM |

![Active Directory Lab Architecture](images/ad-lab-architecture.png)

---

## Project Overview & Walkthrough

### 1. Domain Controller Preparation & AD DS Deployment

* Renamed the server to **`DC01`** via PowerShell (`Rename-Computer -NewName "DC01" -Restart`).
* Configured a static IPv4 address `192.168.122.30`.
* Installed the **Active Directory Domain Services (AD DS)** role along with required management tools (Group Policy Management, AD DS Snap-Ins, and PowerShell modules).
* Promoted `DC01` to a Domain Controller, creating a new forest root domain: **`int.adlab.com`**.

> ![Server Rename PowerShell](images/01-rename-server.png) ![AD DS Role Installation](images/02-add-roles-adds.png) ![DC Promotion Prerequisites Check](images/03-dc-promotion.png) ![Server Manager Dashboard](images/04-server-manager-dashboard.png)

---

### 2. DNS Configuration

* Verified the **Forward Lookup Zone** (`int.adlab.com`) and confirmed automatic `Host (A)` records for `dc01` (`192.168.122.30`) and `pc01` (`192.168.122.35`).
* Created a **Reverse Lookup Zone** (`122.168.192.in-addr.arpa`) and added a Pointer (`PTR`) record for `DC01`.
* Tested network connectivity across the lab subnet using `ping` and `ipconfig`.

> ![DNS Forward Lookup Zone](images/05-dns-forward-lookup.png) ![DNS Reverse Lookup Zone](images/06-dns-reverse-lookup.png) ![Network Connectivity Ping Test](images/07-ping-connectivity.png)

---

### 3. DHCP Configuration

* Installed and authorized the **DHCP Server** role on `DC01`.
* Configured an IPv4 Scope to automatically distribute addresses to client endpoints:
  * **Address Pool:** `192.168.122.35` – `192.168.122.200`
  * **Subnet Mask:** `255.255.255.0`
  * **DNS Server:** `192.168.122.30`
* Verified lease assignment on the Windows 10 client using `ipconfig /release` and `ipconfig /renew`.

> ![DHCP Scope Address Pool](images/08-dhcp-scope.png) ![Client DHCP Lease Renewal](images/09-client-ipconfig-renew.png)

---

### 4. Organizational Units (OUs) & User Management

Created a structured OU hierarchy under `int.adlab.com` to cleanly separate administrative accounts from standard staff accounts:

```text
int.adlab.com
└── adlab
    ├── IT      (Admin / IT accounts)
    └── Staff   (Standard employee accounts)
```

* **Bruce Wayne (`bwayne`)** – Placed in the `IT` OU and granted **Domain Admins** privileges.
* **Hal Jordan (`hjordan`)** – Placed in the `Staff` OU as a standard user with **"User must change password at next logon"** enabled.

> ![ADUC Create User](images/10-aduc-create-user.png) ![Bruce Wayne Group Membership](images/11-aduc-bwayne-admin.png)

---

### 5. Client Domain Join & Authentication Auditing

* Configured the Windows 10 client (`pc01`) to use `192.168.122.30` as its DNS server.
* Successfully joined `pc01` to the **`int.adlab.com`** domain.
* Logged in as `ADLAB\hjordan`, completed the forced first-time password change, and verified the workstation appeared in ADUC under `Computers` and DNS.
* Inspected **Event Viewer (Security Logs)** on `DC01` to verify Kerberos authentication events:
  * `Event ID 4624` (An account was successfully logged on)
  * `Event ID 4768` (Kerberos TGT requested)
  * `Event ID 4769` (Kerberos service ticket requested for `hjordan@INT.ADLAB.COM`)

> ![Client Joined to Domain](images/12-client-domain-join.png) ![Client First Time Login](images/13-client-hjordan-login.png) ![Event Viewer Kerberos Audit](images/14-event-viewer-4769.png)

---

### 6. Group Policy Objects (GPO) & Hardening

Two custom GPOs were created and tested in the environment:

#### A. Company Wallpaper (Linked to `adlab` OU)

* Placed the corporate wallpaper (`wallpaper.jpg`, 1920x1080) inside the SYSVOL share: `C:\Windows\SYSVOL\sysvol\int.adlab.com\scripts\wallpaper.jpg`
* Configured **User Configuration → Policies → Administrative Templates → Desktop → Desktop → Desktop Wallpaper** to point to `\\int.adlab.com\NETLOGON\wallpaper.jpg` (`Center` style).

> ![SYSVOL Wallpaper Share](images/15-sysvol-wallpaper.png) ![GPO Company Wallpaper Configuration](images/16-gpo-company-wallpaper.png)

#### B. Staff Restrictions and Prohibitions (Linked & Enforced on `Staff` OU)

Applied strict least-privilege restrictions to standard users while leaving IT/Admins (`bwayne`) unrestricted:

| Policy Category | Setting | Value / Behavior |
| :--- | :--- | :--- |
| **Control Panel** | Prohibit access to Control Panel and PC settings | Enabled |
| **System** | Prevent access to registry editing tools (`regedit`) | Enabled |
| **System** | Prevent access to the command prompt (`cmd.exe`) | Enabled |
| **System** | Don't run specified Windows applications | Enabled (`chrome.exe`) |
| **File Explorer** | Prevent access to drives from My Computer | Enabled (`Restrict C drive only`) |

> ![GPO Staff Restrictions Settings](images/17-gpo-staff-restrictions.png)

---

### 7. Verification & Testing Results

| Test Case | Standard User (`ADLAB\hjordan`) | IT Admin (`ADLAB\bwayne`) |
| :--- | :--- | :--- |
| **Command Prompt (`cmd`)** | Blocked: *"The command prompt has been disabled by your administrator."* | Full Access |
| **Registry Editor (`regedit`)** | Blocked: *"Registry editing has been disabled by your administrator."* | Full Access |
| **Local Disk (`C:\`) Access** | Blocked: *"This operation has been cancelled due to restrictions..."* | Full Access |
| **Software Installation (`ChromeSetup.exe`)** | Blocked via UAC (requires Admin credentials) & App Restriction | Allowed |
| **Control Panel / Settings** | Blocked | Full Access |

> ![CMD Disabled Verification](images/18-verify-cmd-blocked.png) ![Regedit Disabled Verification](images/19-verify-regedit-blocked.png) ![C Drive Access Blocked](images/20-verify-cdrive-blocked.png) ![Software Install Blocked](images/21-verify-chrome-blocked.png) ![Admin Unrestricted Access](images/22-verify-admin-bwayne.png)

---

---

### 8. Security Groups (AGDLP) & Shared Folder Permissions

Implemented **AGDLP (Accounts → Global → Domain Local → Permissions)** to manage department-based resource access without assigning permissions to individual users.

* Created two HR user accounts under the `HR\Users` OU:
  * **Barry Allen (`ballen`)** – Standard HR employee.
  * **Clark Kent (`ckent`)** – Standard HR employee.
* Created `HR_Users` as a **Global Security Group** and added both accounts.
* Created `HR_Folder_Modify` as a **Domain Local Security Group** and nested `HR_Users` inside it.
* Created a shared folder (`C:\Shares\HR`) on `DC01`, accessible via `\\192.168.122.30\HR`.
* Configured permissions:
  * **NTFS:** `HR_Folder_Modify` – Modify.
  * **Share:** `HR_Folder_Modify` – Change and Read.
* Verified nested group membership using PowerShell (`Get-ADGroupMember -Recursive`).

> ![HR User Accounts](images/23-aduc-hr-users.png) ![HR_Users Global Security Group](images/24-aduc-hr-users-group.png) ![HR_Folder_Modify Domain Local Group](images/25-aduc-hr-folder-modify.png) ![AGDLP Group Nesting](images/26-aduc-agdlp-nesting.png) ![HR Folder NTFS Permissions](images/27-hr-ntfs-permissions.png) ![HR Share Permissions](images/28-hr-share-permissions.png) ![AGDLP PowerShell Verification](images/29-agdlp-powershell-verification.png) ![HR Shared Folder](images/30-hr-shared-folder.png)

---

## Key Takeaways

* Hands-on experience deploying and configuring **Windows Server 2022**, **AD DS**, **DNS**, and **DHCP** from scratch.
* Practical understanding of **OU design**, **Group Policy precedence/enforcement**, and **least-privilege security controls**.
* Ability to verify authentication flows and troubleshoot client-server communication using **PowerShell**, **DNS/DHCP consoles**, and **Windows Event Viewer** (Kerberos Event IDs).

## Future Improvements

* \[ \] Deploy a second Domain Controller (`DC02`) for redundancy and replication testing.
* \[ \] Implement a dedicated Windows Server Update Services (WSUS) or file server with NTFS permissions.
* \[ \] Set up centralized log forwarding (WEC) / SIEM (e.g., Splunk or Wazuh) to monitor AD attacks.
* \[ \] Add a Linux client to the domain to test cross-platform authentication.
