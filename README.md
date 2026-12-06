# 🛡️ Phishing Email Analysis

This project is a phishing email investigation carried out in an isolated lab environment. The sample (`sample-2389.eml`) comes from the open-source [PhishingPot](https://github.com/PhishingPot/phishing-pot) repository, which collects real phishing emails for training and analysis.

The full report is below. The original Word version is also available: [Phishing_Email_Analysis_Report_FINAL_UPDATED.docx](./Phishing_Email_Analysis_Report_FINAL_UPDATED.docx).

## 🎯 Objectives

- Analyze a real-world phishing email sample
- Identify social engineering techniques
- Inspect the headers, sender, domain, and link behavior
- Document threat indicators and recommended defenses
- Practice safe email analysis in an isolated lab

---

## 1. Summary

A suspicious email impersonated the Microsoft account team and claimed "unusual sign-in activity" from Russia/Moscow. The message is designed to alarm the recipient and get them to click a **Report The User** button, which opens a new email addressed to a suspicious domain. This is a phishing attempt that relies on social engineering.

## 2. Email Metadata

| Field | Value |
|---|---|
| From | `ydieo@s43ndybt7g.com` (spoofed sender, not Microsoft) |
| To | `phishing@pot` |
| Subject | Microsoft account unusual sign.in activity |
| Reply-To | `info@secaccinfoaccesses.com` |
| Date/Time | Fri, 08 Dec 2023 01:45:47 +0000 |
| Platform (claimed) | Windows 10 |
| Browser (claimed) | Firefox |

The From and Reply-To addresses use two different domains, and neither belongs to Microsoft. Any reply would go to the attacker-controlled `secaccinfoaccesses.com` domain.

## 3. Social Engineering Indicators

- **Urgency and fear:** Claims a sign-in from Russia/Moscow to cause panic.
- **Authority abuse:** Uses Microsoft branding to build trust.
- **Call to action:** Pushes the user to click "Report The User".
- **Technical misdirection:** Uses a `mailto:` link and odd formatting such as "sign.in".

## 4. Link and Domain Analysis

Hovering over the "Report The User" button shows:

```text
mailto:info@secaccinfoaccesses.com?subject=unusual signin activity&body=Report The User
```

**Domain:** `secaccinfoaccesses.com`

**Findings**

- The domain is unrelated to Microsoft.
- The button does not lead to a website. It opens a pre-filled email to the attacker, so the goal is to start a conversation with the victim rather than to deliver malware directly.
- The domain was checked with VirusTotal and WHOIS (see Steps Taken below).

## 5. Content Red Flags

- Unusual spelling: "sign.in" instead of "sign-in"
- Poor grammar and punctuation
- Generic signature ("The Microsoft account team") with no details
- No personalization with the recipient's name

## 6. Threat Impact

If a user interacts with the email, they could:

- Start a conversation with a malicious actor
- Disclose sensitive information or credentials
- Become the target of follow-up spear-phishing or malware attacks

## 7. Defensive Measures

- Do not interact with suspicious links or buttons.
- Report the email to the security or abuse team.
- Train users to recognize phishing red flags and to inspect links before clicking.
- Block the related domains in mail filtering and firewall systems.

## 8. Indicators of Compromise (IOCs)

| Type | Value |
|---|---|
| Sender address | `ydieo@s43ndybt7g.com` |
| Sender domain | `s43ndybt7g.com` |
| Reply-To address | `info@secaccinfoaccesses.com` |
| Reply-To domain | `secaccinfoaccesses.com` |
| Subject | Microsoft account unusual sign.in activity |

## 9. Tools & Methodology

| Tool | Purpose |
|---|---|
| Thunderbird | View the full message source in a safe environment |
| VirusTotal | URL and domain reputation scanning |
| WHOIS lookup | Domain registration details |
| URLScan.io | Safe inspection of links and redirects |
| Kali Linux VM | Isolated lab analysis environment |
| `dig`, `host`, `nslookup` | DNS inspection of the suspicious domains |

**Steps taken**

1. Opened the phishing email in Thunderbird inside an isolated VM.
2. Extracted the full headers and analyzed the sender information.
3. Hovered over the embedded button and links to inspect their destinations.
4. Submitted the suspicious domain (`secaccinfoaccesses.com`) to VirusTotal and WHOIS.
5. Parsed the `mailto:` link to understand the attacker's intent.
6. Documented the findings, indicators, and threat potential in this report.

## 10. Conclusion

This phishing email uses social engineering to impersonate Microsoft and trick users into contacting the attacker. It shows why careful email inspection and user training matter for preventing credential theft and account compromise.

---

## 🔐 Disclaimer

This project is for educational and training purposes only. No malicious actions were performed, and all analysis was done in an isolated lab environment.

## 👨‍💻 Author

**Michael Ayodele**  
Aspiring SOC Analyst | [LinkedIn](https://www.linkedin.com/in/michael-ayodele-430523335)
