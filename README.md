<div align="center">

# 👋 Olá, I'm Salvador Pontes (`teizinh`)

**Cybersecurity, Networks & Systems Student @ ESTG (Politécnico do Porto)**  
*Systems Programming in Rust • Network Defense • Linux Internals • High-Performance Modding*

<p>
  <img src="https://img.shields.io/badge/Rust-Systems_%26_Security-orange?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Linux-Fedora_%7C_Debian-blue?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Focus-Blue_Team_%26_NIDS-red?style=for-the-badge&logo=shield&logoColor=white" alt="Cybersecurity">
  <img src="https://img.shields.io/badge/Portugal-ESTG_P.PORTO-green?style=for-the-badge" alt="Portugal">
</p>

</div>

```text
┌─ salvador@estg:~ ──────────────────────────────────────────────────────────────────────┐
│ $ whoami   ➜ Salvador Pontes (teizinh)                                                 │
│ $ focus    ➜ NIDS, Honeypots, Raw Packet Inspection, SIEM, Linux Hardening             │
│ $ stack    ➜ Rust • C / C++ • Java • Kotlin • Python • Bash • SQL                      │
│ $ lab      ➜ Fedora Workstation (Wayland) + Debian Home Server (Tailscale / WireGuard) │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛡️ The Sentinela Security Ecosystem

A suite of security & intrusion detection tools built from the ground up with performance, zero bloat, and real-world defensive telemetry in mind:

| Project | Role | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| 🛡️ **[sentinela](https://github.com/teizinh/sentinela)** | **NIDS, Honeypot & SOC Terminal** | `Rust` `Tokio` `Ratatui` `pnet` | Raw `AF_PACKET` scan detection, multi-protocol traps, entropy/tunnel watchdog, MITRE ATT&CK mapping, firewall auto-ban & multi-format SIEM exports (`Linux` & `Windows`) |
| 🛰️ **[sentinela-lite](https://github.com/teizinh/sentinela-lite)** | **Zero-Open-Port Server Watchdog** | `Rust` `pnet` `SHA-256` `systemd` | Built for production Linux servers: zero listening ports, passive Nmap/port-sweep detection, SSH/sudo brute-force alerts & critical file integrity monitoring (FIM) |
| 🗺️ **[sentinela-hub](https://github.com/teizinh/sentinela-hub)** | **SIEM & Correlation Center** | `Rust` `Native GUI` | Multi-host threat correlation dashboard with 2D threat map, forensic inspection & MITRE ATT&CK breakdown |
| 📱 **[sentinela-mobile](https://github.com/teizinh/sentinela-mobile)** | **Pocket NIDS for Android** | `Kotlin` `Jetpack Compose` | Zero-root pocket intrusion & honeypot monitor for Android |

---

## ⚙️ Game Engineering & Systems Optimization

| Project | Role | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| ⚙️ **[Exerion](https://github.com/teizinh/Exerion)** | **10-Era Industrial Minecraft Mod** | `Java` `Rust FFI` `Fabric` `NeoForge` | Structured 10-era tech progression powered by native Rust energy & kinetic graph solvers (`crates/exerion-grid`) achieving sub-millisecond tick performance |

---

## 🧰 Core Stack & Tooling

* **Languages:** Rust, C, C++, Java, Kotlin, Python, Bash, SQL
* **Networking & Security:** Raw Sockets (`AF_PACKET`), `nftables` / `iptables`, WireGuard / Tailscale, OpenSSL, MITRE ATT&CK
* **Systems & Tooling:** Fedora & Debian Linux, `systemd`, Podman / Docker, Git / GitHub Actions CI/CD, `mold` linker

---

## 🦀 Rustacean Corner

```text
       _~^~^~_
   \) /  o o  \ (/
     '_   -   _'
     / '-----' \

  Memory safety:       100%        ✅
  Null pointers:       0           ✅
  Runtime performance: 0.002s      ⚡
  Binary size:         tiny        📦
  Memory usage:        minimal     ✅
  Dependencies:        384 crates  📦

  Compile time:        3 business days 💀
  CPU temperature:     98°C        🔥
  Fan speed:           Boeing 747  ✈️
  Room temperature:    +15°C       🌋
  mold installed:      false       💀
  Sleep schedule:      undefined behavior
  Social life:         Option::None
  Brain:               moved into Rust 🦀
```

```rust
fn weekend_plans(brain: String) {
    let sentinela = brain;
    // error[E0382]: use of moved value: `brain`
    // note: `brain` was already moved into rewriting everything in Rust 🦀
    let social_life = brain;
}
```

---

<div align="center">
  <sub>🔧 <em>Built with Rust, curiosity, and too many late-night terminal sessions.</em></sub>
</div>
