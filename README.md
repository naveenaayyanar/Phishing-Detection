# Phishing Detection System UI

A rule-based phishing URL detection tool built as a Final Year Project for Cyber Forensic Science. The system analyses URLs against 13 security rules and classifies them as **SAFE**, **SUSPICIOUS**, or **PHISHING**.

## Quick Start

```bash
npm i
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 + TypeScript |
| Build Tool | Vite 6 |
| Styling | Tailwind CSS 4 |
| UI Components | shadcn/ui (Radix UI primitives) |
| Icons | Lucide React |

## Project Structure

```
src/
├── app/
│   ├── App.tsx                        ← Root component, state management
│   ├── components/
│   │   ├── landing-page.tsx           ← URL input form + example URLs
│   │   ├── loading-analysis.tsx       ← Animated scan progress screen
│   │   ├── result-card.tsx            ← SAFE / SUSPICIOUS / PHISHING verdict
│   │   ├── rule-analysis.tsx          ← Per-rule breakdown cards
│   │   ├── stats-summary.tsx          ← Scan session statistics
│   │   ├── forensic-log.tsx           ← Timestamped audit log table
│   │   ├── action-buttons.tsx         ← New Analysis + Export Report
│   │   ├── how-it-works.tsx           ← 4-step explainer section
│   │   ├── detection-rules-info.tsx   ← All 13 rules reference cards
│   │   ├── header.tsx                 ← Sticky top navigation
│   │   ├── footer.tsx                 ← Project info footer
│   │   └── ui/                        ← shadcn/ui base components
│   └── utils/
│       └── url-analyzer.ts            ← Core detection engine (13 rules)
└── styles/
    ├── tailwind.css
    ├── index.css
    ├── fonts.css
    └── theme.css
```

## Detection Engine

All detection logic lives in `src/app/utils/url-analyzer.ts`. The `analyzeUrl(url: string)` function runs 13 independent rule checks and returns:

```ts
interface AnalysisResult {
  threatLevel: "SAFE" | "SUSPICIOUS" | "PHISHING";
  riskScore: number;   // 0–100
  rules: RuleResult[]; // one entry per rule
}
```

### Risk Score Thresholds

| Score | Classification |
|---|---|
| 0 – 30 | ✅ SAFE |
| 31 – 60 | ⚠️ SUSPICIOUS |
| 61 – 100 | 🚨 PHISHING |

### All 13 Detection Rules

| # | Rule | Severity | Points |
|---|---|---|---|
| 1 | URL Length Analysis | Low | +10 |
| 2 | IP Address Usage | High | +25 |
| 3 | @ Symbol Detection | High | +30 |
| 4 | Subdomain Count (> 3) | Medium | +15 |
| 5 | Suspicious Keywords | Medium | +8 per keyword |
| 6 | HTTPS Availability | Medium | +20 |
| 7 | URL Shortener Detection | Low | +12 |
| 8 | Typosquatting Detection | High | +30 |
| 9 | Brand Impersonation | High | +30 |
| 10 | Suspicious TLD Detection | High | +30 |
| 11 | Suspicious File Extensions | High | +30 |
| 12 | Non-Standard Port | High | +30 |
| 13 | Suspicious Domain Pattern | High | +30 |

**Rule 5 note:** Score is multiplied by the number of matching keywords, so a URL with 3 suspicious keywords adds 24 points (3 × 8).

### Typosquatting Detection (Rule 8)

Detects number-substitution attacks by normalising digits back to letters before comparing against 24 known brands:

```
0 → o    1 → i    3 → e    5 → s    7 → t    8 → b
```

Example: `g00gle.com` normalises to `google` → **detected**.

### Brand Impersonation (Rule 9)

Triggers when a hostname contains a known brand name **AND** one of: `verify`, `secure`, `login`, `account`, `update`, `confirm` — or the brand is hyphenated (e.g. `paypal-secure.com`).

### Suspicious Domain Patterns (Rule 13)

Three sub-checks:
1. Numeric-only domain (e.g. `122.com`)
2. Domain shorter than 3 characters
3. Random-looking pattern matching `/^[a-z]{2,4}\d{2,4}[a-z]{0,4}$/`

## Test URLs

| URL | Expected | Triggered Rules |
|---|---|---|
| `https://www.google.com` | ✅ SAFE (0) | None |
| `http://g00gle.com` | ⚠️ SUSPICIOUS (50) | HTTP, Typosquatting |
| `http://bit.ly/abc123` | ⚠️ SUSPICIOUS (32) | HTTP, Shortener |
| `http://paypal-verify-account.tk` | 🚨 PHISHING (88) | HTTP, Keywords, Brand Impersonation, Suspicious TLD |
| `http://secure.login.verify.account.paypal.com` | 🚨 PHISHING (83) | HTTP, Subdomains, Keywords, Brand Impersonation |
| `http://192.168.1.1@apple-secure-login.com/update.exe` | 🚨 PHISHING (100) | IP, @Symbol, HTTP, Keywords, Brand Impersonation, File Extension |
| `http://122.com` | ⚠️ SUSPICIOUS (50) | HTTP, Numeric Domain |
| `https://example.com:8080/path` | ⚠️ SUSPICIOUS (30) | Non-Standard Port |
| `https://download.malware.download/virus.exe` | 🚨 PHISHING (90) | Suspicious TLD, File Extension |

## Forensic Log

Every scan is automatically appended to an in-memory forensic log (last 10 entries shown) with:
- ISO timestamp
- Full URL
- Threat level classification
- Numeric risk score

Use **Export Report** (print/PDF) to save the full session log.

## Known Limitations

- **Client-side only** — no network requests are made; analysis is purely structural/lexical
- **No DNS resolution** — cannot verify if a domain actually resolves or is live
- **No WHOIS / certificate checks** — domain age and SSL cert validity are not inspected
- **False positives possible** — legitimate URLs with security keywords (e.g. `https://support.microsoft.com/account/login`) may score higher than expected
- **Rule 5 can stack** — multiple keyword matches multiply the score; a URL with many phishing keywords may hit PHISHING on keywords alone

## Scoring Example

For `http://paypal-verify-account.tk`:

| Rule | Triggered | Points Added |
|---|---|---|
| HTTPS | Yes (HTTP) | +20 |
| Suspicious Keywords | Yes (paypal, verify, account) | +24 |
| Brand Impersonation | Yes (paypal + verify) | +30 |
| Suspicious TLD | Yes (.tk) | +30 |
| **Total** | | **104 → capped at 100** |
| **Result** | | **🚨 PHISHING** |
