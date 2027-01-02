## Day 04: Defender, Audit Policy & Time Sync

**Date:** 2027-01-01

---

## Outstanding Task Resolution

- Verified `sjohnson` → `HR-Staff` membership:

```powershell
Get-ADUser sjohnson -Properties MemberOf | Select-Object Name, SamAccountName, MemberOf
```

| **Name** | **SamAccountName** | **MemberOf** |
|---|---|---|
| Sarah Johnson | `sjohnson` | `CN=HR-Staff,OU=Groups,OU=Sigma Technologies,DC=sigma,DC=local` |

- Updated `New-SigmaEmployee.ps1` to populate the **Department** attribute.

---

## Microsoft Defender — GPO

All settings pushed from `SIGMA-DC01` via **Sigma Workstation Security Policy**.

| **Setting** | **Value** |
|---|---|
| Turn off Real-Time Protection | Disabled |
| Microsoft MAPS membership | Advanced MAPS |
| Send file samples for further analysis | Enabled |

Forced `gpupdate /force` on `SIGMA-WS01`, then verified:

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, IoavProtectionEnabled
```

All four returned `True`.

---

## Advanced Audit Policy Configuration

Configured via GPO, all set to **Success and Failure**:

| **Policy** | **Status** |
|---|---|
| Audit Logon | ✓ |
| Audit User Account Management | ✓ |
| Audit Security Group Management | ✓ |
| Audit Process Creation | ✓ |
| Audit Account Lockout | ✓ |
| Audit Audit Policy Change | ✓ |

- **Include command line in process creation events:** Enabled.
- Verified events appearing in Security log.

---

## Troubleshooting

**Account lockout test:** Computer **restarted** after 5 failed logon attempts instead of simply locking the session. Confirmed the account did lock out as expected.

> Likely cause: the "Shutdown: Allow system to be shut down without having to log on" policy or a VirtualBox-specific interaction with the lock screen. Worth investigating if it recurs.

---

## Time & Timezone

- Configured `SIGMA-DC01` as the authoritative time source (NTP).
- Set timezone to **Eastern** on the DC.
- Verified `SIGMA-WS01` inherits correct timezone from the domain.

---

## Outstanding Tasks

- [ ] Add GPOs for department-specific policies.
- [ ] Install Wazuh agent on `SIGMA-WS01`.
- [ ] Investigate unexpected reboot during lockout test.

---

## Next Steps

1. Install Wazuh agent on `SIGMA-WS01`.
2. Department-specific GPOs (once more users/departments are populated).
