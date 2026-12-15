# Changelog

## 1.6.11-lite (2026-12-16)

### Home Assistant Ingress Asset Fix & UI Cleanup
* **HA Ingress Static Asset Routing**: Automatically prefix `/floorplans/...` and `/icons/...` URLs with `X-Ingress-Path` when running inside Home Assistant Ingress, fixing broken floorplan and icon previews after uploading assets in Add-on mode.
* **First-Login Modal Removal**: Removed the legacy `v1.5.6-LITE` upgrade deployment reminder modal on initial login for a cleaner onboarding experience.

## 1.6.10-lite (2026-11-25)

### Home Assistant Add-on Zero-Config & Ingress Fix
* **Supervisor Auto-Connection**: Enabled `homeassistant_api: true` with zero-config `SUPERVISOR_TOKEN` injection (`http://supervisor/core`) for automatic Home Assistant connection upon Add-on startup.
* **Ingress Request & WebSocket Routing**: Fixed relative API (`/api/v1/...`) and Socket.IO path rewriting under Home Assistant Ingress, resolving 404 login errors and unexpected session logouts when accessing external update APIs.
* **LAN Discovery & Setup Wizard**: Added mDNS/subnet Home Assistant discovery, SSRF protection, and Add-on detection in the first-run setup wizard.

## 1.6.9-lite (2026-11-15)

### Initial Home Assistant Add-on Release
* **Multi-Arch Support**: Official pre-built images for both `linux/arm64` and `linux/amd64` architectures.
* **Home Assistant Ingress**: Fully integrated into Home Assistant sidebar with seamless sub-path fallback and WebSocket streaming.
* **Embedded Redis Daemon**: Integrated lightweight internal Redis server running on `127.0.0.1:6379`, zero external dependencies.
* **Storage Alignment**: All persistent assets (SQLite database, floorplans, icons) unified under Supervisor `/data` volume.
* **Supervisor Watchdog**: Integrated with native `/health` probe for automated self-healing.
