## 📌 SOC Portfolio Project
This playbook was created as part of my SOC Analyst training.

## 📌 Phishing-Investigation-Playbook
 Phishing Email Investigation Playbook

## 📌 Purpose
This playbook guides SOC analysts in investigating phishing emails, malicious links, and attachments.

---

## 📌 Trigger
- Suspicious email reported
- Email security alert triggered
- Suspicious SMS or message reported

---

##  Step 1: Collect Information
- Sender email
- Subject
- Time received
- Links in email
- Attachments
- Screenshot from user

### Ask the User:
- Did you click the link?
- Did you enter your password?
- Did you download anything?

---

##  Step 2: Initial Checks
Look for:
- fake email domain
- urgent message
- login request
- strange links
- spelling errors

---

##  Step 3: Analyze Link (DO NOT CLICK DIRECTLY)

### Use:
- VirusTotal
- urlscan.io
- ANY.RUN

### Steps:
1. Copy link
2. Paste into VirusTotal
3. Check detections
4. Run in urlscan.io
5. Check screenshot and redirects

---

##  Step 4: Analyze Attachment
Check files like:
- .pdf
- .docm
- .zip
- .html

Use:
- VirusTotal
- ANY.RUN

---

##  Step 5: If User Clicked Link
1. Reset password
2. Log out all sessions
3. Enable or reset MFA
4. Check login activity
5. Remove email from inboxes
6. Block sender and link

---

##  Step 6: Document IOCs

| Type | Value | Status |
|------|------|--------|
| Domain | example.com | Malicious |
| URL | hxxp://fake-link | Phishing |

---

##  Step 7: Escalation
Escalate if:
- password was entered
- multiple users affected
- important account involved

---

## 📌 Workflow Diagram

```mermaid
flowchart TD
    A[Email Reported] --> B[Collect Info]
    B --> C[Extract Link]
    C --> D[Check VirusTotal]
    D --> E[Run urlscan]
    E --> F{Malicious?}
    F -->|Yes| G[Block & Reset Password]
    F -->|No| H[Close Case]
    G --> I[Write Report]
```

---

## 📌 Tools Used
- VirusTotal
- urlscan.io
- ANY.RUN

---

## 📌 Skills Demonstrated
- Phishing analysis
- IOC investigation
- Incident response
- SOC workflow design
