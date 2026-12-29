# Day 01: Active Directory Domain Controller

**Date:** 2026-12-12

---

## VM Configuration

| Setting | Value |
|:---|:---|
| Name | `SIGMA-DC01` |
| OS | Windows Server 2022 (64-bit) |
| RAM | 4 GB |
| vCPUs | 2 |
| Disk | 60 GB (Dynamically Allocated) |
| Network | NAT |

**Boot Order Issue:** Optical drive was set to first priority and hard disk second, preventing the VM from booting after the ISO was consumed.

**Resolution:** Corrected boot priority under VM Settings → System → Boot.

---

## Active Directory Setup

- Installed Active Directory Domain Services (AD DS).
- Promoted server to Domain Controller.
- Configured domain: `sigma.local`.
- Successfully authenticated as `SIGMA\Administrator`.

---

## OU Structure

```text
sigma.local
└── Sigma Technologies
    ├── Employees
    ├── Departments
    │   ├── IT
    │   ├── Human Resources
    │   ├── Finance
    │   └── Operations
    ├── Groups
    ├── Service Accounts
    └── Workstations
```

---

## Users & Groups

### User Accounts

| User | SamAccountName | UPN | Group |
|:---|:---|:---|:---|
| John Smith | `jsmith` | jsmith@sigma.local | IT-Staff |
| Sarah Johnson | `sjohnson` | sjohnson@sigma.local | HR-Staff |
| Michael Davis | `mdavis` | mdavis@sigma.local | IT-Staff |

### Security Groups

| Group | Scope | Type |
|:---|:---|:---|
| IT-Staff | Global | Security |
| HR-Staff | Global | Security |

**Verified group membership using PowerShell:**

```powershell
Get-ADUser jsmith -Properties MemberOf |
    Select-Object Name, SamAccountName, MemberOf
```

---

## PowerShell Automation

Created `New-SigmaEmployee.ps1` in `C:\SigmaScripts\` on the domain controller.

**Script functionality:**
- Validates that the specified security group exists.
- Checks for duplicate usernames.
- Prompts for a temporary password using `SecureString`.
- Creates an Active Directory user with `ChangePasswordAtLogon`.
- Adds the new user to the specified security group.

**Full script:** `scripts/New-SigmaEmployee.ps1`

**Testing:** Successfully created Michael Davis and confirmed successful execution.

---

## Group Policy — Account Lockout

Configured account lockout policies through Group Policy Management using the Default Domain Policy.

| Setting | Value |
|:---|:---|
| Account Lockout Threshold | 5 invalid attempts |
| Account Lockout Duration | 15 minutes |
| Reset Lockout Counter | 15 minutes |

Forced Group Policy update and verified the configuration using PowerShell:

```powershell
Get-ADDefaultDomainPasswordPolicy |
    Format-List LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

---

## Troubleshooting

**VirtualBox Clipboard Sharing**

- Installed VirtualBox Guest Additions.
- Started `VBoxTray`.
- Navigated to Devices → Shared Clipboard.
- Enabled Bidirectional clipboard sharing.

---

## Outstanding Tasks

- [ ] Switch from NAT to host-only network when adding CLIENT01.
- [ ] Configure and document static IPv4 for SIGMA-DC01.
- [ ] Verify Sarah Johnson's HR-Staff membership.
- [ ] Update script to populate Department attribute.
- [ ] Add GPOs for department-specific policies.

---

## Next Steps

1. Spin up CLIENT01 (Windows 11 VM).
2. Join CLIENT01 to the `sigma.local` domain.
3. Install Wazuh.
