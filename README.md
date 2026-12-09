# Bitvise SSH Client

Download latest version from Releases:       
**https://github.com/bitvssh/Bitvise-SSH-Client/releases/tag/v9.69**

---

Bitvise SSH Client is a fast, flexible, and full-featured SSH and SFTP client for Windows. Built for system administrators, DevOps engineers, network architects, and developers, it combines a rich multi-tabbed graphical workspace with a complete suite of unattended command-line tools (`sftpc`, `sexec`, `stermc`, `stnlc`).

Designed for clean, reliable operation without bloatware or telemetry, it enables secure remote server management, encrypted file transfers, dynamic SOCKS/HTTP proxy tunneling, and seamless Windows drive mapping over SFTP.

The built-in terminal provides an interactive command-line environment for executing administrative commands, managing services, inspecting system logs, and troubleshooting remote servers. The integrated SFTP client enables secure file uploads, downloads, directory browsing, and remote file management without requiring a separate transfer application.

Bitvise also supports SSH port forwarding, allowing users to securely access network services through an encrypted connection. Local, remote, and dynamic forwarding configurations can be used to connect to internal resources, access restricted services, and create SOCKS-based tunnels.

Additional capabilities include SSH key management, terminal customization, proxy configuration, and session logging. The application can also integrate with command-line workflows through its companion utilities, including stermc and sexec.

## How to Configure Bitvise SSH Client and Connect to a Remote SSH Server

Establishing a secure SSH connection with Bitvise begins with configuring the server address, port, username, and authentication method. The default SSH port is 22, although administrators can specify a different port when connecting to servers with customized SSH configurations.

In the Login tab, enter the remote hostname or IP address and the SSH port. Specify the account username and select the appropriate authentication method. Password authentication requires the account password, while public key authentication uses a private key corresponding to a public key authorized on the remote server.

For key-based authentication, use the Client Key Manager to generate or import an SSH key pair. The private key remains on the local workstation, while the corresponding public key must be configured for the remote account. This approach is commonly used in production environments because it reduces dependence on reusable passwords.

After entering the connection parameters, click Login to establish the SSH session. When connecting to a server for the first time, verify its host key fingerprint before accepting it. Host key verification helps prevent connections to impersonated servers.

Once authentication succeeds, the terminal interface provides access to the remote command-line environment. Administrators can execute shell commands, inspect running processes, manage files, and troubleshoot services.

For frequently accessed infrastructure, save connection profiles with appropriate settings. Separate profiles can be maintained for development, testing, and production servers to reduce configuration errors. Review authentication credentials and connection parameters whenever server access policies change.


## Key Capabilities & Features

### State-of-the-Art Terminal Emulation
* **Multi-Protocol Console:** Full support for **`bvterm`**, **`xterm`**, and **`vt100`** protocols with large scrollback buffers, Unicode rendering, font ligatures, and customizable **Dark Mode** themes.
* **Single-Click Remote Desktop (RDP):** Launch encrypted Windows Remote Desktop sessions tunneled directly over SSH with automatic temporary profile cleanup.

### Graphical & Automated SFTP File Transfer
* **Dual-Pane Graphical SFTP:** Intuitive local/remote file browser supporting recursive directory transfers, transfer resume, and folder mirroring.
* **SFTP Drive Mapping (WinFsp):** Mount remote Linux/Unix filesystems as native Windows drive letters (`Z:\`) with configurable UNC paths.
* **FTP-to-SFTP Bridge:** Built-in local proxy allowing legacy FTP-only applications to connect securely to modern SFTP servers.

### Advanced Port Forwarding & SSH Tunneling
* **Dynamic Proxy Tunneling:** Integrated **SOCKS4 / SOCKS4A / SOCKS5** and **HTTP CONNECT** proxy server for routing browser or application traffic through an encrypted SSH tunnel.
* **Client-to-Server & Server-to-Client Forwarding:** Flexible TCP/IP and Unix domain socket forwarding with jump-host (proxy chaining) and obfuscated SSH support.

### Modern Cryptography & Enterprise Authentication
* **Post-Quantum & Classic Key Exchange:** Supports hybrid post-quantum **ML-KEM / ML-DSA**, `Ed25519`, `ECDSA`, and `RSA` keypairs alongside Windows CNG FIPS 140 compliance.
* **Enterprise Single Sign-On (SSO):** Seamless domain authentication via **Kerberos 5 (GSSAPI)**, **NTLM**, and two-factor **TOTP** verification.

---

## Command-Line Utilities & Portable Mode

Bitvise SSH Client includes dedicated CLI binaries for scripting, CI/CD pipelines, and scheduled tasks:

| Binary | Role & Automation Capability |
| :--- | :--- |
| `BvSsh.exe` | Main Graphical SSH, SFTP, Terminal & Tunneling Workspace |
| `sftpc.exe` | Scriptable command-line SFTP client for automated batch file transfers |
| `sexec.exe` | Remote command execution utility for unattended server administration |
| `stnlc.exe` | Headless command-line SSH port forwarding and SOCKS proxy daemon |
| `stermc.exe` | Lightweight console-based SSH terminal client |
| `spksc.exe` | Public key and keypair management CLI utility |

### Zero-Install Portable Execution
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
