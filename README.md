# 🛡️ Shadow Seekers – Penetration Testing Report  
### *Securing The Masked DJ’s Identity and IT Assets*

## 📌 Overview  
This repository contains the final penetration testing project completed for **ENPM634 – Final Project (Group 15)**. The assessment simulates a real‑world offensive security engagement targeting a fictional organization known as **The Masked DJ**. The objective was to identify vulnerabilities, exploit weaknesses, escalate privileges, and ultimately uncover the identity of the Masked DJ.

A static webpage version of the report is available here:  
🔗 **https://prashanthgadipelli.github.io/Penetration-Testing-Report/**

---

## 🧠 Objectives  
- Evaluate the security posture of The Masked DJ’s IT infrastructure  
- Identify vulnerabilities across Windows, Linux, and cloud systems  
- Demonstrate exploitation and privilege escalation  
- Extract sensitive data and uncover the DJ’s identity  
- Provide actionable remediation steps  

---

## 🕵️‍♂️ Summary of Findings  

### 🔥 High Severity  
- **MS17‑010 (EternalBlue) RCE Vulnerability**  
- **Outdated OS & Missing Patches**  
- **Weak / Reused / Blank Passwords**  
- **Unprotected Active Directory Backup Files**  
- **Plaintext Credentials (KeePass & system files)**  
- **Lack of Firewall Rules**

### ⚠️ Medium Severity  
- Poor network segmentation  
- Exposed KeePass master password  
- Misconfigured SMB shares  

### 🟢 Low Severity  
- AWS IAM credentials exposed on web server  
- Information disclosure in HTML comments  

---

## 🧰 Tools & Technologies Used  

| Category | Tools |
|---------|-------|
| Scanning & Enumeration | Nmap, SMBclient, Impacket |
| Exploitation | Metasploit (EternalBlue, PsExec) |
| Credential Attacks | Hashcat, John the Ripper |
| Post‑Exploitation | Meterpreter, Secretsdump |
| Cloud | AWS CLI |
| OS Targets | Windows 7, Windows Server 2016, Ubuntu 16.04 |
| Reporting | Markdown, PDF, Static Webpage |

---

## 🧩 Attack Path Overview  
1. **Network Discovery** → Nmap scan of subnet  
2. **SMB Enumeration** → Identified MS17‑010 on Windows hosts  
3. **Exploitation** → EternalBlue → SYSTEM shell  
4. **Credential Dumping** → NTLM hashes extracted  
5. **Password Cracking** → Hashcat & John → plaintext credentials  
6. **Lateral Movement** → RDP into IT‑Admin system  
7. **KeePass Compromise** → Retrieved webmaster credentials  
8. **SSH Access to Ubuntu** → Using webmaster creds  
9. **AWS Credential Discovery** → Exposed access keys  
10. **S3 Bucket Access** → Retrieved identity‑revealing images  
11. **Final Flag** → Masked DJ = **Professor Shivers**

---

## 🖼️ Repository Structure  
📁 Penetration-Testing-Report
│── 📄 README.md
│── 📄 ENPM634_FinalProject_Group15.pdf
│── 📁 screenshots/
│── 📁 flags/
│── 📁 exploitation/
│── 📁 enumeration/
│── 📁 aws/
│── 🌐 index.html


---

## 🛠️ How to Use This Repository  
- Review the **PDF report** for the full technical breakdown  
- Explore the **static webpage** for a visual summary  
- Browse the **screenshots** and **flags** for evidence collected  
- Use the structure as a template for future penetration testing documentation  

---

## 🛡️ Recommendations (High‑Level)  
- Patch all systems & disable SMBv1  
- Enforce strong password policies & MFA  
- Implement network segmentation  
- Secure AD backups & sensitive files  
- Remove plaintext credentials  
- Harden AWS IAM configurations  
- Deploy monitoring & alerting tools  

---

## 👥 Team Members  
- **Prashanth Gadipelli**  
- **Sai Halaharvi**  
- **Steve Kwon**  
- **Darpan Nagendra Karur**

---

## 📚 References  
See the full report for detailed citations and references.
