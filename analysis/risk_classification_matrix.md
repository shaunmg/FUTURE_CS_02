# Email Risk Classification Matrix

| Sample ID | Subject / Pretext | Claimed Brand / Sender | SPF / DKIM / DMARC | Primary Technical Indicator | Risk Classification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sample 1** | Copa 2026: R$ 100,000 Prize | Visa (`promocoes701035750`) | Fail / None / None | Google Cloud Run phishing link + victim `?cid=` tracking | **Phishing (High Risk)** |
| **Sample 2** | Someone tried to log in (Samsung S21) | Facebook (`<>` Null Sender) | Fail / None / None | `mailto:` reply-hijack to `@hotmail.com` + 1×1 tracking pixel | **Phishing (High Risk)** |
| **Sample 3** | T-Mobile + HP Special Gift | T-Mobile (`tmobileGQD[.]com`) | Auth Pass, Align Fail / None / Fail | Lookalike domain + rogue `.onmicrosoft.com` tenant bypass | **Phishing (High Risk)** |
| **Sample 4** | Incredible +$300 Welcome Bonus | Wildsino (`miketaison.onmicrosoft[.]com`) | Align Pass, Auth Fail / Fail / None | Unsolicited bulk promo via Klaviyo relay | **Suspicious (Medium Risk)** |
| **Sample 5** | Set 15 goals for next year | Verified Sender (`mx.google.com`) | **PASS / PASS / PASS** | Full DMARC alignment & clean 0s Google relay | **Safe (Low Risk)** |
