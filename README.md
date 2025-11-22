# Analyze-a-Phishing-Email-Sample.
This project conducts a forensic analysis of a suspicious email to identify Indicators of Compromise (IOCs). It involves examining headers for spoofing (SPF/DKIM), dissecting malicious URLs and attachments, and detecting social engineering tactics designed to steal credentials or deploy malware.
[phishing_email_analysis_readme.txt](https://github.com/user-attachments/files/23690865/phishing_email_analysis_readme.txt)
# Phishing Email Analysis

## 1. Sample Phishing Email
**Subject:** Urgent: Your Account Will Be Locked in 24 Hours!

**From:** security-team@micr0soft-support.com

**Body:**
> Dear User,
>
> Your account has been flagged for unusual activity. If you do not verify your account within **24 HOURS**, it will be permanently locked.
>
> Click the link below to restore access:
>
> **https://microsoft.support.verify-login-alert.com**
>
> Failure to act immediately will result in account suspension.
>
> Regards, Microsoft Support

---

## 2. Sender Address Examination (Spoofing)
- The sender domain uses a typo: **micr0soft** ("0" instead of "o").
- Not from the official **@microsoft.com** domain.
- Includes unnecessary wording like "support" to appear legitimate.

**Conclusion:** The sender address is spoofed.

---

## 3. Email Header Analysis
Findings using a header analyzer tool:
- **Reply-To** address does not match the "From" address.
- Origin IP does not belong to Microsoft.
- Email authentication checks: **SPF, DKIM, and DMARC failed**.
- Routing through untrusted mail servers.

**Conclusion:** Email did not originate from Microsoft.

---

## 4. Suspicious Links or Attachments
**Link:** https://microsoft.support.verify-login-alert.com

Issues:
- Not an official Microsoft domain.
- Multiple subdomains designed to appear legitimate.
- Misleading structure.

No attachments present, but phishing emails may include:
- Fake invoices
- PDFs
- ZIP/RAR malware files

---

## 5. Urgent or Threatening Language
Examples of urgency:
- "Your account will be locked in 24 hours!"
- "Failure to act immediately will result in suspension."

**Purpose:** To pressure the recipient into quick, unthinking action.

---

## 6. Mismatched URLs
Hovering over the link reveals the true destination:
- Displayed link: *Microsoft Verification*
- Actual link: http://login-security-update-user-confirmation.xyz/microsoft-login

**Conclusion:** Mismatched link is a clear phishing sign.

---

## 7. Spelling & Grammar Errors
Common issues:
- Awkward phrasing
- Incorrect capitalization
- Generic message not personalized to the recipient

These errors are common in phishing emails.

---

## 8. Summary of Phishing Traits
- Spoofed/suspicious sender email
- Failed authentication (SPF/DKIM/DMARC)
- Urgent and threatening language
- Fake and mismatched URLs
- Typos and grammatical errors
- Generic greeting ("Dear User")
- Strange domain names

---

## Conclusion
The email shows multiple strong indicators of phishing. It is designed to steal login credentials by directing the user to a malicious website using urgency, spoofing, and deceptive links.

---
**This README documents a phishing email analysis for cybersecurity study and lab work.**
