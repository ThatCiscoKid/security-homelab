## Day 02: Windows 11 Client VM

**Date:** 2026-12-14

---

## VM Configuration

| **Setting** | **Value** |
| ----------- | ----------------------- |
| Name | `SIGMA-WS01` |
| OS | Windows 11 Pro (64-bit) |
| RAM | 4 GB |
| vCPUs | 2 |
| Disk | 80 GB |
| Firmware | EFI |

---

## Installation & Troubleshooting

**Issue:** Windows 11 installer blocked with *"This PC doesn't currently meet Windows 11 requirements"* — TPM 2.0 and Secure Boot not detected.

**Resolution:**

1. Enrolled Microsoft and OCLPK signatures via `VBoxManage`:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifynvram "SIGMA-WS01" enrollmssignatures
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifynvram "SIGMA-WS01" enrollorclpk
```

**svg**

2. Added registry bypasses during OOBE:

```reg
HKLM\SYSTEM\Setup\LabConfig
    BypassTPMCheck = 1
    BypassSecureBootCheck = 1
```

**svg**

3. Installation completed; allowed Windows Update to run overnight.

---

## Outstanding Tasks

- [ ] Switch from NAT to host-only network (both DC and client).
- [ ] Configure static IPv4 for `SIGMA-WS01`.
- [ ] Join `SIGMA-WS01` to `sigma.local` domain.
- [ ] Verify Sarah Johnson's HR-Staff membership (carried from Day 01).
- [ ] Install Wazuh agent on client.

---

## Next Steps

1. Configure host-only networking (DC + client).
2. Assign static IPs.
3. Join `SIGMA-WS01` to `sigma.local`.
4. Install Wazuh.
