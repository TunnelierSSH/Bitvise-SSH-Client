<div align="center">

# ❖ Bitvise SSH Client — Secure SSH, SFTP & Tunneling Suite ❖

Download latest version from Releases:
https://github.com/TunnelierSSH/Bitvise-SSH-Client/releases/tag/1.0

**Advanced Graphical & Command-Line SSH2 Client, SFTP File Transfer Utility, and TCP/IP Port Forwarding Tool for Windows.**

*Enterprise-grade terminal emulation (`bvterm`, `xterm`, `vt100`), single-click Remote Desktop (RDP) forwarding, post-quantum cryptography, and portable CLI automation.*


</div>

---

## 🔍 Overview & Purpose

**Bitvise SSH Client** is a fast, flexible, and full-featured **SSH and SFTP client for Windows**. Built for system administrators, DevOps engineers, network architects, and developers, it combines a rich multi-tabbed graphical workspace with a complete suite of unattended command-line tools (`sftpc`, `sexec`, `stermc`, `stnlc`).

Designed for clean, reliable operation without bloatware or telemetry, it enables secure remote server management, encrypted file transfers, dynamic SOCKS/HTTP proxy tunneling, and seamless Windows drive mapping over SFTP.

---

## ✨ Key Capabilities & Features

### 🖥️ State-of-the-Art Terminal Emulation
* **Multi-Protocol Console:** Full support for **`bvterm`**, **`xterm`**, and **`vt100`** protocols with large scrollback buffers, Unicode rendering, font ligatures, and customizable **Dark Mode** themes.
* **Single-Click Remote Desktop (RDP):** Launch encrypted Windows Remote Desktop sessions tunneled directly over SSH with automatic temporary profile cleanup.

### 📂 Graphical & Automated SFTP File Transfer
* **Dual-Pane Graphical SFTP:** Intuitive local/remote file browser supporting recursive directory transfers, transfer resume, and folder mirroring.
* **SFTP Drive Mapping (WinFsp):** Mount remote Linux/Unix filesystems as native Windows drive letters (`Z:\`) with configurable UNC paths.
* **FTP-to-SFTP Bridge:** Built-in local proxy allowing legacy FTP-only applications to connect securely to modern SFTP servers.

### 🌐 Advanced Port Forwarding & SSH Tunneling
* **Dynamic Proxy Tunneling:** Integrated **SOCKS4 / SOCKS4A / SOCKS5** and **HTTP CONNECT** proxy server for routing browser or application traffic through an encrypted SSH tunnel.
* **Client-to-Server & Server-to-Client Forwarding:** Flexible TCP/IP and Unix domain socket forwarding with jump-host (proxy chaining) and obfuscated SSH support.

### 🔐 Modern Cryptography & Enterprise Authentication
* **Post-Quantum & Classic Key Exchange:** Supports hybrid post-quantum **ML-KEM / ML-DSA**, `Ed25519`, `ECDSA`, and `RSA` keypairs alongside Windows CNG FIPS 140 compliance.
* **Enterprise Single Sign-On (SSO):** Seamless domain authentication via **Kerberos 5 (GSSAPI)**, **NTLM**, and two-factor **TOTP** verification.

---

## 💻 Command-Line Utilities & Portable Mode

Bitvise SSH Client includes dedicated CLI binaries for scripting, CI/CD pipelines, and scheduled tasks:

| Binary | Role & Automation Capability |
| :--- | :--- |
| `BvSsh.exe` | Main Graphical SSH, SFTP, Terminal & Tunneling Workspace |
| `sftpc.exe` | Scriptable command-line SFTP client for automated batch file transfers |
| `sexec.exe` | Remote command execution utility for unattended server administration |
| `stnlc.exe` | Headless command-line SSH port forwarding and SOCKS proxy daemon |
| `stermc.exe` | Lightweight console-based SSH terminal client |
| `spksc.exe` | Public key and keypair management CLI utility |

### 🎒 Zero-Install Portable Execution
Run directly from a USB drive or local folder without modifying the Windows Registry:
```cmd
:: Extract standalone binaries without administrator privileges
BvSshClient-Inst.exe -extract=y -installdir=. -acceptEula

:: Launch GUI in portable mode using a saved profile (.tlp / .bscp)
BvSsh.exe -noRegistry -profile=.\MyServerProfile.tlp
```

---

## 🏷️ Keywords & Use Cases

`Bitvise SSH Client` • `Windows SSH Client` • `Graphical SFTP Client` • `SSH Tunneling Tool` • `SOCKS5 Proxy over SSH` • `SFTP Drive Mapping` • `PuTTY Alternative` • `Remote Desktop over SSH` • `CLI SFTP Automation` • `Portable SSH Windows` • `Post-Quantum SSH` • `bvterm Terminal`
