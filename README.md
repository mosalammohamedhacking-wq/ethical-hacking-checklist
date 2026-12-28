# ethical-hacking-checklist

Interactive penetration testing checklists and field reference packed into a single offline HTML app. Built to keep scope, commands, flagged issues, and notes in one place during labs, CTFs, and authorized assessments.

> Authorized targets and written scope only. Never run active scans or exploits outside approved boundaries.

## Live Demo & Screenshot

- Local: open `ethical-hacking-checklists.html` (or `index.html`) in any modern browser.
- GitHub Pages: enable Pages on your default branch to run it directly from the repo.

![SecChecklist preview](assets/preview.png)

## What Is Inside

- **14 domains:** Pre-Engagement, OSINT & Recon, Network, Web Apps, API Security, Active Directory, Linux & Host, Cloud (AWS/Azure/GCP), Docker & K8s, Mobile Apps, Wireless & RF, IoT & Hardware, Social & Physical, Post-Exploit & Reporting.
- **Triage states:** mark items done, `N/A`, or flag findings with severity (`critical` to `info`) and short summaries.
- **Field notes & commands:** expand any row for objectives, tool tags, copyable commands, and auto-saved notes.
- **Search & filters:** quick search (`/`) plus status and priority filters.
- **Portability:** export full Markdown checklists, findings-only Markdown reports, print/PDF, or JSON backups (and re-import them).

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `/` | Focus search |
| `J` / `K` | Move down / up across visible rows |
| `X` | Toggle completed |
| `N` | Toggle `N/A` |
| `E` | Expand / collapse details & notes |
| `F` | Flag / edit finding |
| `Esc` | Close modal or mobile drawer |

## Storage & Caveats

- State is persisted locally in `localStorage` (`secchecklist_state_v1`); clearing site data wipes your session unless you export a JSON snapshot first.
- Some reference snippets assume authorized lab tooling (for example `nmap`, `subfinder`, `httpx`, `ffuf`, `netexec`, `certipy`, `trivy`, `sqlmap`).
- Browser clipboard copy requires HTTPS or `localhost`.

## Repo Layout

```text
.
├── ethical-hacking-checklists.html
├── README.md
└── assets/
    └── preview.png
