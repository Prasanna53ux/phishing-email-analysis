# Phishing Email Analysis Report

**Name:** Prasanna Tayade  
**Date:** 5th August 2025  

---

## Objective
To identify phishing characteristics in a suspicious email sample, following the outlined steps and using basic analysis tools.

---

## Analysis

### 1. Sample Email
I used a publicly available phishing email sample for this report.

### 2. Sender’s Email Address
- The sender appeared as: `secure@micros0ft-support.com`  
- **Observation:** The domain is similar to Microsoft but is misspelled (“micros0ft” uses a zero instead of a letter O). This suggests the sender is spoofed.

### 3. Email Headers
- Checked the email headers using a free online header analyzer.  
- **Observation:** The sender’s address (“From” header) and “Reply-To” address do not match. The originating server is not related to Microsoft.  
- **Conclusion:** Discrepancies here are a red flag for phishing.

### 4. Suspicious Links/Attachments
- The email has a link labeled **“Restore Account Access.”**  
- **Observation:** Hovering over the link shows it actually leads to [http://malicious-link.net/restore](http://malicious-link.net/restore).  
- **Note:** No attachments were present in this sample.

### 5. Urgent or Threatening Language
- The email says:  
  > “Your account will be locked in 24 hours if you do not confirm your details.”  
- **Observation:** The message uses urgency and threats to scare the recipient into acting quickly.

### 6. Mismatched URLs
- The text displays: “www.microsoft.com”  
- **Observation:** On hovering, the real link is not microsoft.com but a suspicious site. This is a common phishing tactic.

### 7. Spelling or Grammar Errors
- Example found:  
  > “You account are in danger, please verify informations.”  
- **Observation:** Several sentences are poorly written with grammatical mistakes.

### 8. Summary of Phishing Traits
- Sender’s address is spoofed and uses a lookalike domain.  
- Email headers show mismatching and suspicious origins.  
- The link in the email points to a malicious site.  
- The message uses urgent and threatening language.  
- The URLs are mismatched.  
- Contains multiple spelling and grammar errors.

---

## Conclusion
Based on the findings above, this email is a clear example of a phishing attempt. It uses typical phishing tricks such as fake sender addresses, urgent language, mismatched URLs, and poor grammar.
