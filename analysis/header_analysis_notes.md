# Phishing Email Header & Technical Analysis Notes

## Sample 1: Visa World Cup 2026 Prize Scam (`sample_01_visa_spoof.txt`)
* **Classification:** Phishing (High Risk)
* **Claimed Sender (`From`):** `Visa <nao-responder-Visa701035750@promocoes701035750>`
* **Subject:** `Copa 2026: Oportunidade de prêmio no valor de R$ 100.000,00 — ID: 152092200`
* **Originating IP:** `95.179.194.86`
* **Authentication Results:** SPF None/Fail | DKIM None | DMARC None (No DMARC Record)
* **Malicious Destination URL (Defanged):** `hxxps://cop4asojateosom0-1094100152898.us-central1.run[.]app/?cid=phishing@pot@hotmail.com`
* **Key Indicators:**
  * Display name impersonates Visa while sending from an unrelated domain (`promocoes701035750`).
  * Abuses legitimate Google Cloud Run infrastructure (`us-central1.run[.]app`) to host the scam page behind HTTPS.
  * Embeds victim email tracking (`?cid=`) in the CTA button and leaves behind a phishing-kit HTML comment (`Substitua o href="SITE"`).

---

## Sample 2: Facebook Unauthorized Login Alert (`sample_02_facebook_login_spoof.txt`)
* **Classification:** Phishing (High Risk)
* **Claimed Sender (`From`):** `"Facebook" <>` (Null sender address)
* **Return-Path:** `bounce@inventorecfety.co[.]uk`
* **Reply-To:** `solutionteam-recognizd23@hotmail[.]com`
* **Subject:** `Someone tried to log in To Your Account, User ID : phishing@pot`
* **Originating IP:** `89.144.44.6`
* **Authentication Results:** SPF None/Fail | DKIM None | DMARC None (No DMARC Record)
* **Malicious Action & Tracking Links (Defanged):**
  * **Reply-Hijack CTA:** `mailto:solutionteam-recognizd23@hotmail[.]com?subject=Send+Statement`
  * **Hidden Tracking Pixel:** `hxxp://thebandalisty[.]com/track/o36845Apifd18708448SHLH1821750Sga33636mLOQ176`
* **Key Indicators:**
  * Uses a null sender (`<>`) and routes `Return-Path` through an unrelated domain (`inventorecfety.co[.]uk`).
  * Clones genuine Facebook HTML formatting while injecting obfuscated garbage HTML tags at the top to evade spam filters.
  * Uses a `mailto:` button instead of a phishing URL to lure victims into replying directly to a free `@hotmail.com` account, paired with a 1×1 tracking pixel.

---

## Sample 3: T-Mobile + HP Customer Gift Lookalike (`sample_03_tmobile_typosquat.txt`)
* **Classification:** Phishing (High Risk)
* **Claimed Sender (`From`):** `" T-Mobile " <info@tmobileGQD[.]com>`
* **Return-Path:** `wkhs7ijql1@cnulibxk.onmicrosoft[.]com`
* **Subject:** `T-Mobile + HP: A special gift for our valued customers | No. EUF-961365`
* **Originating IP:** `64.120.94.224`
* **Authentication Results:** SPF Authenticated (for `.onmicrosoft.com` envelope) | SPF Alignment Fail | DKIM None | DMARC Fail
* **Key Indicators:**
  * Uses a typosquatted lookalike domain (`tmobileGQD[.]com`) in the visible `From:` header while sending from an unrelated Microsoft 365 tenant (`cnulibxk.onmicrosoft[.]com`).
  * Demonstrates **SPF Alignment Bypass**: basic SPF passes for the envelope tenant, but DMARC alignment fails because the visible brand domain does not match.

---

## Sample 4: Unsolicited Casino Promotional Blast (`sample_04_suspicious_promo.txt`)
* **Classification:** Suspicious (Medium Risk)
* **Claimed Sender (`From`):** `Wildsino casino rewards <winter.scott@miketaison.onmicrosoft[.]com>`
* **Relay Infrastructure:** Klaviyo (`klaviyomail[.]com`) / Google API (`gmailapi.google[.]com`)
* **Subject:** `Incredible +$300 Welcome Bonus Offer!`
* **Authentication Results:** SPF Alignment Pass | SPF Authenticated Fail (over multi-hop relay) | DKIM Fail | DMARC None
* **Key Indicators:**
  * Unsolicited high-reward gambling/promotional bait routed through a commercial bulk email service (Klaviyo) using an unrelated `.onmicrosoft.com` sender.
  * Does not directly impersonate an internal corporate login or bank, but exhibits unverified domain reputation and bulk graymail behavior requiring caution and spam filtering.

---

## Sample 5: Verified Legitimate Baseline (`sample_05_safe_baseline.txt`)
* **Classification:** Safe (Low Risk)
* **Subject:** `Set 15 goals for next year`
* **Relay Infrastructure:** Verified Google mail servers (`mx.google.com`, `0 seconds` relay delay)
* **Authentication Results:** SPF Authenticated & Aligned (PASS) | DKIM Authenticated & Aligned (PASS) | DMARC Compliant (PASS)
* **Key Indicators:**
  * Full cryptographic alignment across SPF, DKIM, and DMARC with zero header discrepancies or suspicious redirects.
