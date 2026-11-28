# Marstek Firmware Downloader

**Download, back up and archive firmware for Marstek energy storage devices** —
Marstek Venus D, Venus E, Venus C, Venus A and B2500. A free, modern, mobile-friendly
web tool: log in with your Marstek account, see which **OTA firmware updates** are
available, **download the firmware before you install the update**, and help preserve
every version in a community firmware archive.

Made because Marstek firmware downloads disappear the moment an update is installed —
this tool lets the community **check, download and back up Marstek firmware** while
it's still available.

> **Unofficial community tool** — not affiliated with, endorsed by, or supported by
> Marstek. Use at your own risk.

**▶️ Use it now (no install):** <https://sphings-dev.de/marstek/marstek-fw-checker/>

<p align="center">
  <a href="https://github.com/sphings79/marstek-fw-checker">
    <img alt="Star this project on GitHub" src="https://img.shields.io/github/stars/sphings79/marstek-fw-checker?style=social">
  </a>
</p>

> ⭐ **Found this useful? A star on GitHub is hugely appreciated** — it helps other
> Marstek owners discover the tool and keeps the firmware archive growing.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/02-overview.png" alt="Device overview with per-device update badges" width="80%">
</p>

<p align="center">
  <img src="docs/screenshots/03-firmware-details.png" alt="Firmware details: download, donate, FC41D, translation" width="49%">
  <img src="docs/screenshots/01-login.png" alt="Login screen" width="49%">
</p>

<p align="center">
  <img src="docs/screenshots/04-overview-mobile.png" alt="Mobile overview" width="32%">
</p>

<p align="center"><em>Fully responsive (desktop &amp; mobile) and theme-aware (light &amp; dark).</em></p>

---

## What it does

- 🔐 **Login with your Marstek app account** — the same email + password. Credentials
  are only used for the query and are **never stored**.
- 📱 **Device overview** — each device card shows its product image and checks for
  updates in the background: **✓ Up to date** or **⬆ Update: Control 150, …** (the new
  version, like the app shows it).
- 📦 **Per-module firmware** — Control (EMS), BMS, MPPT, Inverter (Micro) and CT
  devices, each with its own version, release notes and download.
- 📡 **FC41D communication module** — download the WLAN-module `.rbl` firmware and
  donate it to the archive.
- ⬇️ **Download & donate in one click** — downloading also contributes the firmware
  to the community archive (a separate *Donate only* button exists too).
- 🌐 **Release-note translation** — Chinese notes translate to English on demand.
- 🌗 **Light / dark mode** toggle (remembers your choice).
- 🛠️ **Power-user tools** — raw API responses, an editable API tester, read-only
  advanced device settings, and a *Submit RAW data* button that sends a diagnostic
  dump to a **private** repo (not public) to help debug device-specific issues.

> **Important:** firmware can only be secured **while the update has not been
> installed yet**. Once you trigger the update on the device, Marstek stops serving
> the download link — so download/donate **before** updating.

---

## Supported devices

| Device | Type code |
|--------|-----------|
| Marstek Venus D | `VNSD-0` |
| Marstek Venus A | `VNSA-0` |
| Marstek Venus E Pro | `VEPRO-0` (unconfirmed, may change) |
| Marstek Venus E Mini | `VNSEMINI-0` |
| Marstek Venus E Max | `VEMAX-0` (unconfirmed, may change) |
| Marstek Venus E 4.0 (V4) | `VNSE4-0` (unconfirmed, may change) |
| Marstek Venus E 3.0 (V3) | `VNSE3-0` |
| Marstek Venus E (V1 / V2) | `HMG-50` |
| Marstek Venus C | `HMG-25` |
| Marstek B2500-D | `HMJ-2` |
| Marstek smart meter / CT (e.g. CT002, P1) | `HME-3`, `HME-4` |
| Marstek Jupiter C Plus | `JPLS-8H` |
| Marstek P1 Meter CT003 | `SMR-0` |
| Marstek Saturn M microinverter 800 W | `HMI-1` |
| Marstek Saturn M2-1000 microinverter 1000 W | `HMI-5` |
| Marstek CT002 Smart Power Meter TPM2-100CT | `TPM2-0` |
| Marstek Venus E 2.0 | `HMG-1` |
| FC41D Wi-Fi / communication module | firmware type on Venus / B2500 |

Development and testing focus on the **Venus D (VNSD-0)**. Other models use the same
Marstek cloud API and are supported on a best-effort basis — if your device isn't
listed but appears in your Marstek account, it will very likely still work.

---

## Installing a firmware version

This tool **downloads and archives** firmware — it does **not** flash it onto the
device. To actually install a specific version manually, use **Venus Control**, the
sibling tool that performs firmware updates over **Bluetooth** (Control/EMS, BMS,
MPPT and Micro-Inverter modules):

**➡️ <https://sphings-dev.de/marstek/control/>** &nbsp;·&nbsp; source:
[github.com/sphings79/venuscontrol](https://github.com/sphings79/venuscontrol)

You can of course also let the **official Marstek app** apply the update — but once
you do, the download link disappears, so **download / donate the firmware here
first**.

---

## The firmware archive

Donated firmware is preserved in a companion repository so versions stay available
even if Marstek removes them:

**➡️ <https://github.com/sphings79/marstek-firmware-archiv>**

Submitting from this tool opens an issue there; a GitHub Action verifies and files
the firmware automatically (per device, module and version). Of your device data,
only the **device type and installed version** are submitted.

---

## How it works

A **React + TypeScript + Vite + MUI** single-page app, plus a small **Node/Express**
backend that:

- proxies the Marstek cloud API (the browser can't call it directly — CORS), and
- talks to GitHub for the archive-donation / diagnostics features (needs a token).

```
Browser ── HTTPS ──> Apache (reverse proxy) ──> Node/Express :3000 ──> dist/ + API proxy
```

The device firmware itself is fetched straight from Marstek's CDN; the tool only
resolves the download URLs.

---

## Development

Requires Node.js ≥ 20.19.

```bash
npm install

# terminal 1 — backend (proxy + archive/diagnostics functions) on :3000
npm run server

# terminal 2 — Vite dev server on :5173 (proxies /.netlify/functions to :3000)
npm run dev
```

Then open <http://localhost:5173/marstek/marstek-fw-checker/>.

The archive-donation / diagnostics features need a `GITHUB_TOKEN` (see
[DEPLOY.md](DEPLOY.md)); login, update checking and downloads work without one.

Build the production bundle:

```bash
npm run build   # tsc + vite build -> dist/
```

### Regenerating the screenshots

The screenshots above use generic demo data (no real account) via a `?demo=` route
and Playwright — see [docs/screenshots.mjs](docs/screenshots.mjs).

---

## Deployment

See **[DEPLOY.md](DEPLOY.md)** — full from-scratch install, the GitHub token setup,
updating (`./deploy.sh`), and rollback.

---

## Privacy

- Your Marstek credentials are used only for the live query and are **never stored**.
- An archive submission is public. Of your device data it contains only the **device
  type and installed firmware version** — no ID, serial, MAC or device name.
- **Submit RAW data** is a separate, optional button: it sends the full device
  data and API responses to a **private** repository for debugging.
- The token used for GitHub lives only on the server, never in the browser.

---

## Credits & license

- Maintained by **[sphings79](https://github.com/sphings79)**.
- Fork of the original tool by **Remko Weijnen** — original repo:
  `github.com/rweijnen/marstek-fw-checker`.
- Sibling project: **[Venus Control](https://sphings-dev.de/marstek/control/)** —
  cloud-free Bluetooth control panel for Marstek Venus.

MIT License.

---

<sub><strong>Keywords:</strong> Marstek firmware download · Marstek firmware backup ·
Marstek Venus D firmware · Marstek Venus E firmware · Marstek Venus C / Venus A firmware ·
Marstek B2500 firmware · Marstek OTA update · FC41D firmware · Marstek firmware archive ·
download Marstek firmware before update.</sub>
