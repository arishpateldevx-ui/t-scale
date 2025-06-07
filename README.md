<div align="center">
  <img src="assets/tscale-logo.png" alt="T-Scale VPN" width="96" />
  <h1>T-Scale VPN</h1>
  <p><strong>Zero-Trust End-to-End Encrypted Private Network Client</strong></p>

  <p>
    <a href="#download">
      <img src="https://img.shields.io/badge/version-v2.0.22-0ea5e9?style=for-the-badge" alt="Version" />
    </a>
    <a href="#download">
      <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Android-1e293b?style=for-the-badge" alt="Platform" />
    </a>
    <a href="#pricing--premium-access">
      <img src="https://img.shields.io/badge/service-Premium%20Required-10b981?style=for-the-badge" alt="Premium Service" />
    </a>
  </p>

  <p>
    <a href="#download">Download Client</a> •
    <a href="#features">Features</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#pricing--premium-access">Pricing &amp; Setup</a> •
    <a href="#checksum-verification">Verification</a>
  </p>
</div>

---

## Overview

**T-Scale VPN** is a lightweight, high-performance desktop and mobile VPN client engineered for private, encrypted access to dedicated networks and internal applications.

The T-Scale Client application is publicly available for download. **Active VPN connectivity, account provisioning, and private network setup require a T-Scale Premium plan.**

---

## Download

Download the latest signed installers directly below (or from the [`downloads/`](downloads) folder):

| Platform | Package | Requirements | Direct Download |
| :--- | :--- | :--- | :--- |
| **Windows (64-bit)** | `TScale-Client-Setup.exe` | Windows 10 / 11 (x64) | [Download Windows Setup](https://github.com/arishpateldevx-ui/t-scale/raw/main/downloads/TScale-Client-Setup.exe) |
| **Android** | `TScale-Android.apk` | Android 7.0+ (API 24+) | [Download Android APK](https://github.com/arishpateldevx-ui/t-scale/raw/main/downloads/TScale-Android.apk) |

> **Note:** An active T-Scale Premium subscription is required to sign in and establish an encrypted connection. See [Pricing & Premium Access](#pricing--premium-access) below.

---

## Features

- **Modern End-to-End Encryption** — Powered by WireGuard® cryptography for low latency, rapid handshakes, and minimal resource overhead.
- **One-Click Connectivity** — Clean desktop and mobile interface with instant Connect / Disconnect and single-click Windows system tray controls.
- **Smart Split-Tunneling** — Routes authorized private destinations seamlessly while keeping standard internet traffic fast and direct.
- **Automatic Failover** — Multi-route resilience keeps sessions online automatically if a network path degrades.
- **Signed Over-the-Air Updates** — Cryptographically verified updates keep the client up to date without manual reinstallation.
- **Multi-Account Support** — Isolated per-account device keys allow switching accounts safely on the same device.

---

## Quick Start

1. **Download & Install**
   - **Windows:** Run `TScale-Client-Setup.exe` and complete the guided setup.
   - **Android:** Open `TScale-Android.apk` and confirm installation.
2. **Sign In**
   - Launch **T-Scale VPN** and enter the credentials provisioned under your active Premium plan.
3. **Connect**
   - Once authorized, select **Connect** to establish the encrypted tunnel.

---

## Pricing & Premium Access

While the T-Scale Client is publicly downloadable, **private infrastructure setup, user provisioning, and active VPN access require a T-Scale Premium subscription.**

| Plan | Team *(1–10 Users)* | Business *(10–100 Users)* | Enterprise *(100+ / Other)* |
| :--- | :---: | :---: | :---: |
| **Monthly Price** | **$20 / month** | **$100 / month** | **Custom** |
| **Active Users** | 1 – 10 users | 10 – 100 users | 100+ users / Custom |
| **Full Private Setup & Provisioning** | Included | Included | Dedicated Custom Deployment |
| **Supported Platforms** | Windows & Android | Windows & Android | Windows, Android & Custom |
| **Encrypted Split-Tunnel Routes** | Included | Unlimited | Unlimited + Custom Policies |
| **Multi-Route Failover** | Standard | Priority | High-Availability Cluster |
| **Support** | Standard | Priority | Dedicated SLA |

### Request Setup & Premium Access

To activate a Premium plan, schedule setup, or request custom enterprise pricing, open an inquiry via this repository's [**Issues**](https://github.com/arishpateldevx-ui/t-scale/issues) or [**Discussions**](https://github.com/arishpateldevx-ui/t-scale/discussions) tab.

---

## Checksum Verification

Verify installer integrity before installation against the SHA-256 hashes published in [`CHECKSUMS.txt`](CHECKSUMS.txt):

```powershell
# Windows (PowerShell)
Get-FileHash .\TScale-Client-Setup.exe -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum TScale-Client-Setup.exe TScale-Android.apk
```

---

## Frequently Asked Questions

**Can the client be used without a Premium plan?**
The client application is publicly available to download and install, but an active T-Scale Premium plan and setup are required to authenticate and establish a VPN tunnel.

**Are multiple devices supported per user?**
Yes. Device quotas and access policies are configured during Premium onboarding and can be scaled at any time.

**How are client updates delivered?**
The T-Scale Client checks for cryptographically signed updates automatically and also supports manual update checks directly from the application.

---

## Security & License

- Review [`SECURITY.md`](SECURITY.md) for security and vulnerability reporting procedures.
- Use of the T-Scale VPN Client software is governed by the [`LICENSE`](LICENSE) agreement.
- See [`CHANGELOG.md`](CHANGELOG.md) for release history.
