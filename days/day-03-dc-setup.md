## Day 03: Networking, Domain Join & GPO

**Date:** 2026-12-17

---

## Networking — Internal Adapter

Confirmed Windows Update completed on `SIGMA-WS01`.

Switched both VMs from **NAT** to **Internal Network** (`SigmaLab`).

| **Device** | **IP Address** |
|---|---|
| `SIGMA-DC01` | `192.168.50.10` |
| `SIGMA-WS01` | `192.168.50.20` |

- Subnet mask: `255.255.255.0`
- DNS server: `192.168.50.10`

### Static IP Configuration

**SIGMA-DC01:**

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.50.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.50.10
```

**SIGMA-WS01:**

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.50.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.50.10
```

### Verification

- Ping confirmed bidirectional connectivity.
- `nslookup sigma.local` resolved successfully from the workstation.

---

## Domain Join

- Joined `SIGMA-WS01` to `sigma.local` using the domain `Administrator` account.
- Rebooted; logged in as `SIGMA\jsmith`.

---

## Group Policy — Workstation Security

### New GPO: `Sigma Workstation Security Policy`

| **Setting** | **Value** |
|---|---|
| Automatic screen lock | Enabled |
| Password expiration warning | 3 days |
| Account lockout threshold | 5 invalid attempts |

- Linked to **Workstations** OU.
- Moved `SIGMA-WS01` into `Sigma Technologies → Workstations`.
- Forced `gpupdate /force` as `jsmith` on the workstation.
- Verified policy applied.

---

## Outstanding Tasks

- [ ] Verify Sarah Johnson's HR-Staff membership (carried from Day 01).
- [ ] Update `New-SigmaEmployee.ps1` to populate Department attribute.
- [ ] Add GPOs for department-specific policies.
- [ ] Install Wazuh agent on `SIGMA-WS01`.
