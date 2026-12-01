<div align="center">

# TicketNote Pro 2.0
### IT Helpdesk Note Generator — by Kayock

**Less typing. Better documentation. More time for technical support.**

![Version](https://img.shields.io/badge/version-2.0-2563eb)
![Runtime](https://img.shields.io/badge/runtime-browser-16a34a)
![Dependencies](https://img.shields.io/badge/dependencies-zero-16a34a)
![Mode](https://img.shields.io/badge/mode-offline-334155)

[**Download the application**](https://raw.githubusercontent.com/kayock/IT-Note-Generator-/main/TicketNote-Pro.html) · [Features](#features) · [Getting started](#getting-started) · [Privacy and security](#privacy-and-security)

</div>

TicketNote Pro is a lightweight, local-first documentation companion for service desk analysts, deskside technicians, and IT support teams. Build consistent, professional ticket notes from reusable troubleshooting checklists, without a server, AI model, subscription, or ticketing-system integration.

## Screenshots

| Dark mode | Light mode |
| --- | --- |
| ![Dark mode screenshot](screenshots/dark.webp) | ![Light mode screenshot](screenshots/light.webp) |

*Screenshots supplied by the project author; reduced-size previews of the 2.0 interface.*

## Features

| Capability | Description |
| --- | --- |
| **36 built-in presets** | Ready-to-customize troubleshooting statements across eight categories. |
| **Action checklists** | Select only the actions you actually performed. Nothing is selected by default. |
| **Personal library** | Create, edit, duplicate, delete, favorite, and organize presets. |
| **Fast navigation** | Full-text search, category filters, and recently used presets. |
| **Note composition** | Append or replace body text, edit freely, and undo or redo changes. |
| **Ticket metadata** | Optional user, ticket number, asset, status, and timestamp. |
| **Five output formats** | Plain work note, structured incident, resolution, customer update, and escalation/handoff. |
| **Copy and paste** | Live preview, word/character count, quick actions, and Ctrl+Enter shortcut. |
| **Portable library** | Export and import JSON preset libraries without exporting ticket drafts. |
| **Local-first design** | Single HTML file, native CSS and JavaScript, no external runtime assets. |

## Preset coverage

- **AD & Accounts:** password resets, account unlocks, domain trust, and authentication.
- **Google Workspace:** 2-Step Verification, Chrome sync, Gmail, Drive, Chat, and Calendar.
- **TRAILS & OSN:** application access and troubleshooting documentation.
- **Remote & OS:** remote support, updates, BitLocker, and software troubleshooting.
- **Network & Hardware:** connectivity, VPN, shared drives, and peripherals.
- **Deskside & Assets:** equipment and workstation support.
- **Customer Contact:** follow-ups and contact attempts.
- **Escalation & Routing:** handoffs and assignment documentation.

These are documentation templates, not automated troubleshooting commands or approved operational procedures.

## Getting started

1. Download [TicketNote-Pro.html](https://github.com/kayock/IT-Note-Generator-/blob/main/TicketNote-Pro.html) using GitHub's download/raw option and save it locally.
2. Open the saved file in a modern browser such as Chrome or Edge. No installation or build step is needed.
3. Search or filter the presets, then open one and select only the actions performed.
4. Add relevant ticket metadata, findings, verification, or next steps.
5. Review the final preview, then choose **Copy note** or press **Ctrl+Enter**.
6. Paste into your approved ticketing system and review before submitting.

### Example output

```text
Ticket: INC-EXAMPLE | Status: Waiting on User

Verified user identity according to approved procedure.
Reset Active Directory password.
Sent follow-up message to user.
```

Example only; never document an action that was not performed.

### Managing templates

Use **New preset** to define a title, category, and one action per line. Each card offers edit, duplicate, delete, and favorite controls. Export your library before migrating browsers or moving the HTML file. Imports merge by preset ID, replacing matching IDs while retaining other entries. Only share sanitized, approved templates.

## Privacy and security

- The application contains no external runtime libraries, telemetry, model calls, or backend.
- Content Security Policy restricts network connections; inline application code and styles are permitted.
- Presets, favorites, recent preset IDs, and theme preferences use browser local storage where supported. Drafts and undo history remain in application memory.
- Potential secrets are checked using pattern matching, and the application's copy action blocks flagged notes. This is not comprehensive data-loss prevention; manual copying, browser extensions, operating-system clipboard history, and other external processes are outside its control.
- Browser policies can restrict storage or clipboard access for local files. Export libraries regularly. If automatic copying is unavailable, the application may select the preview for manual copying.
- Never store passwords, recovery keys, authentication tokens, or real customer data in preset libraries. Follow your organization's approved procedures and data-handling policies.

This independent project is not endorsed by any government agency or named product vendor. Obtain organizational approval before using it with production ticket data.

## Architecture

```text
TicketNote-Pro.html
  HTML interface + responsive native CSS
  JavaScript preset library and local preferences
  Action selection + in-memory note state
  Metadata and format rendering
  Pattern-based warnings + clipboard output
```

No npm install, Python runtime, API key, server, or database is required. The source is the runnable application.

## Validation and limitations

Version 2.0 is a development release. JavaScript syntax validation was performed during preparation; full automated browser testing and enterprise deployment qualification have not been completed. The provided screenshots show the interface running, not proof of complete functional coverage.

Before deploying, test using fictional data: all five formats, checklist selection, append/replace, undo/redo, import/export, persistence, clipboard behavior, and warning patterns. Review templates for your actual policies and approved support procedures.

## Feedback

Use [GitHub Issues](https://github.com/kayock/IT-Note-Generator-/issues) for bugs, feature ideas, and template suggestions. Include browser version and steps to reproduce, using fictional ticket information only.

---

**TicketNote Pro — by Kayock.** Built for the people who keep IT running.
