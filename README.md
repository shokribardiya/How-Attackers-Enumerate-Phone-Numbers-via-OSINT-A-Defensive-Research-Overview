# How-Attackers-Enumerate-Phone-Numbers-via-OSINT-A-Defensive-Research-Overview
How Attackers Enumerate Phone Numbers via OSINT: A Defensive Research Overview **Author: Bardiya Shokri**
---

## Abstract

This paper examines the reconnaissance techniques adversaries use to correlate a target's real name with their phone number, with the goal of helping security professionals identify exposure vectors and implement countermeasures.

---

## 1. Introduction

Phone number harvesting is a critical first stage in social engineering, SIM-swapping, smishing, and account takeover attacks. Understanding how threat actors perform this enumeration is essential for defenders, privacy engineers, and incident responders.

---

## 2. Attack Surface Overview

### 2.1 Social Media Enumeration

Platforms such as Facebook, Instagram, LinkedIn, and Telegram frequently expose phone numbers directly or indirectly:

- **Facebook's "Find Friends" API abuse** — historically allowed querying by phone number or reverse-lookup by name combined with mutual connections.
- **LinkedIn scraping** — public profiles sometimes list contact info; premium data brokers aggregate this at scale.
- **Telegram username enumeration** — if a user has enabled "everyone can find me by phone number," searching their username reveals the linked number via the API.

### 2.2 Data Broker Aggregators

Websites such as Spokeo, Whitepages, BeenVerified, and Intelius aggregate public records (voter rolls, court filings, address histories) and sell reverse lookups. An attacker needs only a full name and approximate location to retrieve a phone number within seconds.

### 2.3 Leaked Database Cross-Referencing

Large credential dumps (e.g., the 2021 Facebook leak of ~533M records, or various telecom breaches) contain name–phone–email triplets. Attackers use tools like:

- `h8mail` — email and phone correlation from breach data
- Custom scripts querying breach-aggregation APIs (e.g., HaveIBeenPwned-style services with broader scope)

### 2.4 People Search Engines & Google Dorking

Google dorks can surface phone numbers indexed from public sources:

```
"Bardiya Shokri" "phone" OR "contact" OR "tel" site:linkedin.com OR site:github.com
```

Or more broadly:
```
"Bardiya Shokri" "+1" OR "mobile" filetype:pdf
```

### 2.5 WHOIS & Domain Registration Records

If the target owns a domain, pre-GDPR WHOIS records (or current registrars that don't fully redact) may list a registrant phone number alongside the name.

### 2.6 Public Records & Government Databases

In many jurisdictions, the following are legally public:
- Business registration records (LLC filings often include owner phone numbers)
- Court documents
- Electoral rolls
- Property records

Aggregators scrape these continuously.

---

## 3. OSINT Toolchain Used by Adversaries

| Tool | Purpose |
|------|---------|
| **Maltego** | Graph-based correlation of identity data |
| **theHarvester** | Email/name/domain enumeration |
| **Sherlock** | Username presence across 300+ platforms |
| **PhoneInfoga** | Phone number OSINT and carrier lookup |
| **Recon-ng** | Modular web reconnaissance framework |
| **SpiderFoot** | Automated OSINT collection pipeline |

---

## 4. Attack Chain: Step-by-Step Example

```
1. Attacker inputs: Full name → "John Smith, New York"
2. Google dorking → finds LinkedIn profile
3. LinkedIn → reveals email domain (john.smith@company.com)
4. theHarvester → enumerates similar emails from company domain
5. Breach database lookup → email matched to phone in 2021 Facebook dump
6. PhoneInfoga → validates carrier, country, line type
7. Result: Phone number confirmed with high confidence
```

---

## 5. Defensive Countermeasures

### For Individuals:
- **Opt out** of data broker sites (use DeleteMe or manual opt-out requests)
- Use a **virtual phone number** (e.g., Google Voice) for public-facing registrations
- Audit your **social media privacy settings** — restrict phone number visibility
- Never list your real number on domain registrations — use registrar privacy

### For Organizations:
- Conduct **periodic OSINT audits** against your employees' public footprint
- Implement **employee awareness training** on phone number exposure
- Use **threat intelligence feeds** to monitor breach databases for corporate phone numbers
- Adopt **DMARC/SPF/DKIM** to reduce phishing leverage once a number is obtained

---

## 6. Legal & Ethical Considerations

All techniques described in this paper are documented for **defensive and educational purposes only**. Unauthorized access to personal data, use of scraping tools against platform ToS, or purchase of illegally obtained data constitutes criminal activity under laws including:

- **CFAA** (Computer Fraud and Abuse Act, USA)
- **GDPR** (EU General Data Protection Regulation)
- **Computer Misuse Act** (UK)

Researchers must operate within IRB frameworks, bug bounty scopes, or authorized penetration testing agreements.

---

## 7. Conclusion

Phone number enumeration is a low-barrier, high-yield attack primitive. The convergence of data broker ecosystems, social media APIs, and breach databases makes it trivially achievable for motivated adversaries. Effective defense requires continuous privacy hygiene, proactive data removal, and organizational OSINT red-teaming.

---

*Author: Bardiya Shokri | Security Research | 2026*
