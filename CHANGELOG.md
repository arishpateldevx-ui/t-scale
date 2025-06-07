# Changelog

All notable user-facing changes to the **T-Scale VPN Client** are documented here.

## [2.0.22] - 2026-11-29

### Added
- Dedicated per-account device key isolation for seamless account switching on the same device.
- Reactive single-click system tray controls with direct Connect / Disconnect actions on Windows.
- Clean synchronized shutdown when exiting from the system tray.
- Built-in live activity logs with filtering and one-click copy.

### Improved
- Faster tunnel reconnection and automatic route policy refresh while connected.
- Hardened Windows installer reliability with automatic service lifecycle cleanup.
- Strict version verification on updates to prevent accidental rollbacks.

## [2.0.0] - 2026-11-28

### Added
- Initial public release of **T-Scale VPN** for Windows (`TScale-Client-Setup.exe`) and Android (`TScale-Android.apk`).
- End-to-end encrypted WireGuard® split-tunneling with automatic multi-route failover.
- Signed over-the-air update verification.
