# Phishing Email Analysis – Cybersecurity Internship Task-2

Welcome! This repository contains my analysis for the phishing email detection task assigned during my cybersecurity internship.

1. The objective was to analyze a **fake phishing email** and compare it with a **legitimate email header** using online tools and technical indicators like SPF, DKIM, and DMARC.

 2. Task Overview

 3. Goal: 
Identify phishing characteristics in a suspicious email and verify a real email's authenticity through header analysis.

 4. Skills Used:  
- Email threat analysis  
- Header authentication (SPF, DKIM, DMARC)  
- Social engineering awareness  
- Online security tools


5.  Phishing Email Sample

   File: `phishing_email_sample.txt`

> From: "Amazon Support" <alerts@amazon-verification-support.com>  
> Subject: Urgent: Your Account Will Be Suspended  

> Dear Customer,  
> We've detected suspicious activity on your Amazon account.  
> Click below to verify:  
> [https://amazon-support-check.com/verify](#)  
 
> If you don't act in 24 hours, your account will be permanently suspended.

6. What Makes This a Phishing Email?

- Fake domain (`@amazon-verification-support.com` instead of `@amazon.com`)
- Threatening tone: “Account will be suspended”
- Generic greeting (“Dear Customer”)
- Suspicious link disguised as Amazon
- Classic use of fear-based **social engineering**


7. Real Email Header Analysis (Dropbox)

 File: `email_header_real.txt`  
 Analyzed using [Google Email Header Analyzer](https://toolbox.googleapps.com/apps/messageheader/)

8. Results:

| Check | Result |
|-------|--------|
| SPF   | ✅ Pass – Sent from authorized IP (`13.111.83.42`) |
| DKIM  | ✅ Pass – Verified domain signature |
| DMARC | ✅ Pass – Domain policies enforced |
| Delivery | ✅ Fast and encrypted (via TLS/ESMTPS
