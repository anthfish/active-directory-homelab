# AD + Splunk Detection Homelab

**Status: In Progress**

A small home lab simulating a mini SOC environment: an Active Directory domain, a centralized logging pipeline into Splunk, and a planned attack-simulation phase to test what actually gets detected. Built as part of my hands-on lab work transitioning into IT/cybersecurity (see [anthfish.com](https://anthfish.com) for the rest of my portfolio).

I'm publishing this mid-build rather than waiting for a "finished" state — the build process, the pipeline configuration, and the troubleshooting along the way are as much the point as the end result.

## Why this project

Most entry-level AD tutorials stop at "domain controller exists." This lab goes further: instrument every machine so activity is actually logged and searchable, then (once the domain is fully joined) simulate real attacker behavior against the target and go find it in the logs. The goal is to walk through the whole lifecycle — build, instrument, attack, detect — not just stand up infrastructure.

## Architecture

| Role | Machine | OS | Static IP |
|---|---|---|---|
| Domain Controller | ADDC01 | Windows Server 2022 | 192.168.10.7 |
| Splunk Server | — | Ubuntu Server | 192.168.10.10 |
| Domain Target | target-pc | Windows 10 | (target of domain join) |
| Attacker | — | Kali Linux | — |

Plus a virtual switch and router connecting everything. Full network diagram (built in draw.io) below.

![Network Diagram](diagrams/network-diagram.png)

All VMs run in Oracle VirtualBox. Installer integrity was verified via SHA256 checksum before use.

## Project Phases

### Phase 1 — Environment Build ✅
- Installed and configured all 4 VMs: Windows 10 (target), Kali Linux (attacker), Windows Server 2022 (domain controller), Ubuntu Server (Splunk)
- Verified installer checksums before use

### Phase 2 — Logging Pipeline ✅
**Splunk server:**
- Configured static IP (192.168.10.10) via netplan
- Installed Splunk Enterprise for Linux
- Created a dedicated `endpoint` index
- Enabled receiving on port 9997

**Target PC:**
- Installed Splunk Universal Forwarder
- Installed Sysmon using [Olaf Hartong's sysmonconfig.xml](https://github.com/olafhartong/sysmon-modular) for enhanced telemetry
- Configured `inputs.conf` to forward Sysmon events to the `endpoint` index
- Verified ingestion — confirmed 6,000+ events indexed and searchable in Splunk (`index=endpoint`), validated via host/source/sourcetype fields

![Splunk search showing target-pc and ADDC01 actively sending data](screenshots/splunk-search-reporting.png)

### Phase 3 — Active Directory ⏳ (blocked, in progress)
- Set static IP on ADDC01 (192.168.10.7)
- Installed the Active Directory Domain Services role
- Promoted ADDC01 to a domain controller
- Created the domain: `anthfish.local`
- Created 2 users in Active Directory Users and Computers

![ADUC showing the anthfish.local domain and users](screenshots/aduc-domain-users.png)

**Remaining:**
- [ ] Join target-pc to `anthfish.local`
- [ ] Authenticate on target-pc as a domain user

**Current blocker:** target-pc is running Windows 10 **Home**, which doesn't support domain join — see the troubleshooting log below. Resolving by purchasing a genuine Windows 10 Pro key to do an in-place edition upgrade (preserves the existing Sysmon/Splunk forwarder setup — no reinstall needed).

### Phase 4 — Attack Simulation & Detection 📋 (planned)
Once the domain join is complete:
- Enable RDP access from the Kali attacker box
- Run a brute-force attempt against target-pc
- Deploy Atomic Red Team (ART) to simulate additional adversary techniques
- Pull the resulting activity in Splunk across all four machines (Windows Server, target PC, Splunk server, Kali) and document what was — and wasn't — caught

This phase is the main point of the lab: proving the pipeline built in Phase 2 actually surfaces real attacker behavior, not just idle telemetry.

## Troubleshooting Log

**1. Domain option greyed out on target-pc**
System Properties → Computer Name → Change had "Domain" disabled, forcing Workgroup. Confirmed via `winver` that target-pc is Windows 10 Home — Microsoft excludes Home from domain join entirely (Pro/Enterprise/Education only).

![Domain option greyed out in System Properties](screenshots/domain-greyed-out.png)

**2. Attempted edition swap with a generic key**
Tried Microsoft's published generic Windows 10 Pro edition key via `slmgr /ipk` to unlock Pro features without a purchased license. Failed with `Error 0xC004F069` — `slmgr` only manages activation keys within the current edition; it doesn't perform an edition change.

![slmgr edition swap error 0xC004F069](screenshots/slmgr-error.png)

**3. Attempted edition upgrade via Settings**
Used Settings → Update & Security → Activation → Change product key with the same generic key — the correct tool for edition changes. Failed with `Error 0xC004F213` / `0x803fa067` — "Unable to upgrade your edition." Root cause: the underlying Windows 10 Home install was never activated with a valid digital license, so there was nothing legitimate for the generic key to upgrade from.

![Activation error — Unable to upgrade your edition](screenshots/activation-error.png)

**4. Decision point**
Rather than reinstall target-pc from scratch (and redo the Sysmon/Splunk forwarder setup), decided to purchase a genuine Windows 10 Pro key. A real key validates against Microsoft's activation servers and performs a true in-place edition upgrade, preserving all existing configuration.

## Screenshots

Screenshots are embedded inline above, next to the step or error they document. All source images live in `/screenshots`.

## Tools Used

- Oracle VirtualBox
- Windows Server 2022, Windows 10, Ubuntu Server, Kali Linux
- Active Directory Domain Services / ADUC
- Splunk Enterprise, Splunk Universal Forwarder
- Sysmon (Olaf Hartong sysmon-modular config)
- Atomic Red Team *(planned)*

---
*Part of my IT/cybersecurity portfolio — [anthfish.com](https://anthfish.com) | [github.com/anthfish](https://github.com/anthfish)*
