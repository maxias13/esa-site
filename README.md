# Cisco ESA / SEG — Best Practices Reference

A single-file, browser-only reference hub for **Cisco Email Security Appliance (ESA)**
and **Cisco Secure Email Gateway (SEG)**. Every recommendation is sourced from
the official **Cisco AsyncOS 16.0** documentation.

> Open `index.html` directly, or serve the folder with any static HTTP server.
> No build step, no `npm install`, no backend.

---

## What's inside

The site is a 4-tab workspace. Everything is client-side.

| Tab | Purpose |
|---|---|
| 🏠 **Overview** | Recommended release, critical 2026 advisories, EoVSS dates, and a map of the 12 best-practice sections. |
| ⭐ **Best Practices** | 12 expandable sections, each with a summary, **must-do** checklist, verbatim CLI snippet, and links to the matching Cisco doc chapter. |
| 📦 **AsyncOS Versions** | Release lifecycle table (16.0.x, 15.5.x, 15.0.x), EoVSS dates, upgrade-path guidance. |
| 📋 **Quick Reference** | Cheat-sheet of the most-used CLI commands (`listenerconfig`, `dkimconfig`, `dmarcconfig`, `policyconfig`, `ampconfig`, `destconfig`, …). |

### Best Practices — the 12 sections

1. **SPF / DKIM / DMARC Verification** — enable all three, never leave DMARC at defaults
2. **HAT Sender Groups & SBRS Thresholds** — correct SBRS placement, `none` → SUSPECTLIST
3. **RAT — Recipient Access Table** — explicit accept entries, no open relays
4. **Anti-Spam (IMS / CASE)** — recommended thresholds, greymail / marketing handling
5. **Anti-Virus (Sophos / McAfee)** — dual-engine policy, action mapping
6. **AMP — File Reputation & File Analysis** — cloud lookup, sandbox submission
7. **Outbreak Filters** — heuristic outbreak quarantine, URL rewrite
8. **URL Filtering** — URL reputation, click-time protection
9. **TLS Configuration** — TLS version / cipher hardening, per-domain `destconfig`
10. **Logging & SIEM** — log subscriptions, syslog push, retention
11. **SEG Cloud Features** — what's only available in the cloud SEG offering
12. **AsyncOS Version Lifecycle** — release trains, patch cadence, EoVSS planning

---

## Getting started

```bash
# Just open it
open index.html

# …or serve it (recommended so all features behave normally)
python3 -m http.server 8766
# then visit http://localhost:8766/
```

No dependencies. No build. The site is one self-contained `index.html`.

---

## Repository layout

```
esa-site/
├── index.html                          # Entire site (UI + content + logic)
├── .gitignore
├── .github/
│   └── workflows/
│       └── deploy.yml                  # GitHub Pages auto-deploy
├── Download_Files/                     # (reserved) bundled reference assets
├── data/                               # (reserved) optional JSON / data
└── scripts/                            # (reserved) optional helper scripts
```

---

## Deployment

The site auto-deploys to **GitHub Pages** on every push to `main` via
`.github/workflows/deploy.yml`. The published URL is:

```
https://maxias13.github.io/esa-site/
```

The workflow runs a placeholder substitution (`__FEEDBACK_TOKEN__`) so a future
in-app feedback feature can be enabled without touching the source. Until that
feature is added, the substitution is a no-op.

---

## Privacy

- No telemetry.
- No upload, no fetch of user data.
- The site is fully static — your browser only fetches `index.html` from
  GitHub Pages (or your local server).

---

## Source of truth

All configuration guidance is drawn from the official Cisco documentation set:

- [Cisco Secure Email Gateway — User Guide for AsyncOS 16.0](https://www.cisco.com/c/en/us/td/docs/security/esa/esa16-0/user_guide/b_ESA_Admin_Guide_16-0.html)
- [Cisco Secure Email Gateway — Release Notes for AsyncOS 16.0](https://www.cisco.com/c/en/us/td/docs/security/esa/esa16-0/release_notes/Secure_Email_Gateway_16-0_Release_Notes.html)
- [Cisco Secure Email — Software Download](https://software.cisco.com/download/home/286119632)

When a section's "must-do" or CLI block contradicts a newer Cisco TechZone
or Field Notice, the Cisco source wins — please open an issue with the
specific URL and revision so the page can be updated.

---

## License

Internal use. See repository owner for redistribution terms.
