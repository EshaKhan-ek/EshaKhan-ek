# Esha Khan

SOC Analyst · Malware Reverse Engineering · Digital Forensics & Incident Response

Islamabad, Pakistan · [LinkedIn](https://www.linkedin.com/in/eshaakhan) · eshakhan2870@gmail.com

---

> 969 registry and filesystem changes in the first 60 seconds. That's how
> long a Zbot dropper needs before you've even finished reading the alert.
> This profile is what I've learned chasing numbers like that back to a
> root cause.

---

## Status

```
role        SOC Analyst Intern, ITSOLERA PVT LTD
research    Hybrid quantum-classical neural networks for intrusion
            detection, Horizon Tech Services / NSTP
education   BS Cybersecurity, COMSATS University Islamabad
seeking     SOC Analyst · DFIR · Malware Analysis roles
```

---

## How I work a case

```
   sample in hand
        │
        ▼
   hash + VT check ──── 64/72 engines flag it, now what
        │
        ▼
   static triage ────── PEStudio: entropy, imports, compiler timestamp
        │
        ▼
   dynamic detonation ── isolated VM, Regshot + FakeNet-NG + Wireshark
        │
        ▼
   disassembly ──────── Ghidra, when the sample stops answering questions
        │
        ▼
   IOC extraction ────── map to MITRE ATT&CK, write it up so someone
                          else doesn't have to start from zero
```

---

## Case log

| Target | Finding | Stack |
|---|---|---|
| **Zeus Banking Trojan** | Fake Flash-update dropper, `SetWindowsHookExA` keylogging, C2 beaconing over TLS 1.2 on 443 | Ghidra · PEStudio · FakeNet-NG |
| **WannaCry** | Detonated live in a monitored VM; 6 techniques mapped, from `T1486` (encryption) to `T1490` (recovery inhibition) | pfSense · Suricata · Wazuh · Sysmon |
| **SOC alert backlog** | Root cause: no automation layer. SSH brute-force alerts now hit Slack in real time instead of a dashboard nobody's watching | Python · n8n · Docker |
| **Disk & memory images** | Reconstructed an incident timeline from a compromised host for NEC Pakistan | Autopsy · Volatility · FTK Imager |

---

## Toolbelt

**Detection & response** Wazuh · Suricata · pfSense · Sysmon
**Reverse engineering** Ghidra · PEStudio · FakeNet-NG · Regshot
**Forensics** Autopsy · Volatility · FTK Imager
**Frameworks** MITRE ATT&CK · NIST SP 800-61

---

## Repos worth opening

- **Sentinel IDS** — a rule-based expert system where every alert comes
  with its own derivation trace, back to the raw observation that
  triggered it. Built because "trust me, it's malicious" isn't a finding.
- **Epidemic Grid** — MPI + OpenMP distributed simulation with a live
  dashboard. The one repo here where nothing is trying to breach anything.
- **Wazuh × n8n pipeline** — the automation layer from the case log above,
  in full.

---

## Activity

<img height="150" src="https://github-readme-stats.vercel.app/api?username=EshaKhan-ek&show_icons=true&hide_border=true&theme=default&hide_title=true" />

---

<sub>All samples analyzed in isolated lab environments. No production systems were harmed in the making of this profile.</sub>
