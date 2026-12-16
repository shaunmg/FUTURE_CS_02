# FUTURE_CS_02 – Phishing Email Detection & Security Awareness

A cybersecurity internship project completed as part of the **Future Interns Cyber Security Internship Program (2026)**.

## Project Overview
The objective of this assessment is to analyze real-world email samples for social engineering indicators, header authentication failures (`SPF`, `DKIM`, `DMARC`), and malicious HTML payloads from a Security Operations (SOC) and Governance, Risk, and Compliance (GRC) perspective—translating technical forensic findings into a practical employee security awareness and incident response guide.

## Assessment Scope & Ethics
- **Dataset Analyzed:** 5 email samples (4 real-world samples sourced from `rf-peixoto/phishing_pot` and 1 verified legitimate baseline email).
- **Assessment Date:** December 16, 2026
- **Scope Classification:** Static / Offline Analysis Only
  - **Allowed:** Raw header inspection, cryptographic authentication validation (`SPF`/`DKIM`/`DMARC`), relay path tracing, and plain-text HTML source review.
  - **Strictly Excluded:** Clicking external URLs, interacting with attacker `Reply-To` or `mailto:` addresses, downloading attachments, or executing dynamic payloads.
- **Safety & Privacy Controls:** All URLs in archived samples were neutralized via defanging (`http` $\rightarrow$ `hxxp`), and recipient email addresses/IPs in the baseline sample were redacted prior to publication.

## Tools Used
- **MXToolbox Email Header Analyzer:** Evaluated `DMARC`, `SPF`, and `DKIM` alignment, server-to-server relay delays, and originating sender IP addresses.
- **Google Admin Toolbox Messageheader:** Cross-verified routing hops and delivery timestamps.
- **Notepad / Plain-Text Inspection:** Safely reviewed raw `.eml` headers and HTML bodies to identify hidden redirects, `mailto:` reply traps, and 1×1 tracking pixels without rendering active content.
- **Canva:** Designed the client-ready **Phishing Detection & Employee Awareness Report (PDF)**.

## Summary of Analyzed Samples

| # | Sample | Claimed Brand / Sender | Risk Level | Key Technical Finding | Recommended Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Visa World Cup 2026 Prize Scam | Visa (`promocoes701035750`) | **Phishing (High)** | `SPF`/`DKIM`/`DMARC` fail; abuses Google Cloud Run (`run[.]app`) to host scam link with victim `?cid=` tracking. | Block sender IP/domain, purge from inboxes, and alert users against prize/reward lures. |
| **2** | Facebook Unauthorized Login Alert | Facebook (`<>` Null Sender) | **Phishing (High)** | Null sender + `Return-Path` mismatch (`inventorecfety.co[.]uk`); uses `mailto:` reply-hijack to `@hotmail.com` and a 1×1 tracking pixel. | Block `Reply-To` address, enforce DMARC reject policies, and train staff on `mailto:` social engineering. |
| **3** | T-Mobile + HP Customer Gift | T-Mobile (`tmobileGQD[.]com`) | **Phishing (High)** | Typosquatted lookalike domain sent via rogue `.onmicrosoft.com` tenant (`SPF` auth passes for envelope, `DMARC` alignment fails). | Enforce strict DMARC alignment (`p=reject`) to stop lookalike domain spoofing. |
| **4** | Unsolicited Casino Bonus Blast | Wildsino (`miketaison.onmicrosoft[.]com`) | **Suspicious (Medium)** | Unsolicited promotional bait routed via Klaviyo relay; mixed authentication signals and unverified sender reputation. | Quarantine as bulk spam/graymail and advise employees not to engage with unverified promos. |
| **5** | Verified Legitimate Baseline | Shopify (`email@email.shopify.com`) | **Safe (Low)** | Full `SPF`, `DKIM` (dual signature), and `DMARC` (`p=REJECT`) alignment with clean `0s` Google relay. | Baseline reference—no remediation required. |

## Repository Structure

```text
FUTURE_CS_02/
├── analysis/           # Detailed header forensic notes and risk classification matrix
├── report/             # Final Canva Phishing Detection & Awareness Report (PDF)
├── samples/            # Defanged and sanitized raw email samples (.txt)
├── screenshots/        # Cropped MXToolbox header analysis evidence
└── README.md           # Project scope, methodology, and findings summary
