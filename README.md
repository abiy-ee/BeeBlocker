<p align="center">
  <img src="banner.png" alt="BeeBlocker Security banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.1-black" alt="Version 3.0.1">
  <img src="https://img.shields.io/badge/manifest-V3-black" alt="Manifest V3">
  <img src="https://img.shields.io/badge/Firefox-140%2B-black" alt="Firefox 140+">
  <img src="https://img.shields.io/badge/Edge%20%7C%20Chrome-111%2B-black" alt="Edge and Chrome 111+">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#product-tour">Product tour</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#privacy-and-permissions">Privacy</a> ·
  <a href="#support">Support</a>
</p>

---

## Overview

BeeBlocker Security is a browser extension that reduces ads, trackers and unwanted redirects. It gives you clear controls, a quiet monochrome interface and keeps your data on your own device.

## Product tour

### Popup and settings

<p align="center">
  <img src="preview.png" alt="BeeBlocker popup and settings page" width="100%">
</p>

### Floating panel

<p align="center">
  <img src="panel.png" alt="BeeBlocker floating panel" width="300">
</p>

See block counts, pause protection, hide an element or open Picture-in-Picture without leaving the page.

## Capabilities

| Area | What you get |
|---|---|
| **Ad and tracker blocking** | A built-in list of popular networks, plus your own domains with export and import |
| **Anti-redirect** | Stops popups, closes unwanted ad tabs and restores a hijacked tab |
| **Element blocker** | Click any leftover banner to hide it on that site |
| **Site pause** | Turn protection off for one site when a login or payment fails |
| **Page warnings** | Heuristic alerts for suspicious pages and risky downloads |
| **Notifications** | Five sound options, each alert can be turned off |
| **Personalization** | Three sensitivity levels, panel transparency, seven languages |

## Why BeeBlocker

- **Private by design.** No data is collected or sent to any server.
- **Easy to audit.** Plain JavaScript, HTML and CSS, with no build step or third-party libraries.
- **In your control.** Each main protection has its own switch.

## Installation

Download and extract the package for your browser, then:

| Browser | Steps |
|---|---|
| **Firefox** | Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, select `manifest.json` |
| **Edge** | Open `edge://extensions`, turn on **Developer mode**, choose **Load unpacked** |
| **Chrome** | Open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked** |

Refresh any open tabs afterwards.

## Privacy and permissions

Read the full **[Privacy Policy](https://abiy-ee.github.io/BeeBlocker/privacy)**.

| Permission | Why it is needed |
|---|---|
| `<all_urls>`, `webRequest`, `declarativeNetRequest` | Block and count ad and tracker requests |
| `tabs`, `webNavigation` | Detect and close redirect tabs |
| `activeTab` | Scan the current page from the popup |
| `storage` | Save your settings and counts |
| `notifications` | Report blocked redirects |

## Known limitations

- The built-in rule list is small, so some ads and redirects can get through.
- Phishing detection is heuristic and does not replace antivirus software.
- Network block counts are estimates.
- Picture-in-Picture from the panel is not available in Firefox.
- Some text is not translated yet.

## Support

Open an **Issue** with the site address, what you clicked and your browser version.

---

<p align="center"><sub>BeeBlocker Security · Developed by Abi Devangga · <a href="https://abiy-ee.github.io/BeeBlocker/privacy">Privacy Policy</a></sub></p>
