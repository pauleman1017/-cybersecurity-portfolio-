# Final Incident Report — AllSafe PoS Compromise

**Analyst:** Paul Edetanlen (pauleman1017)
**Case:** CySER Workshop — Digital Forensics
**Host:** `10.1.1.10` (Windows, PoS Workstation)
**Image:** `memory.dmp`
**Tools:** VirtualBox, Kali Linux 2025.1c, Volatility 3
**Date:** November 28, 2026
**Severity:** HIGH — Customer PII staged for exfiltration

---

## 1. Executive Summary

A PoS workstation was compromised via a phishing email impersonating "Gideon" that tricked the user into downloading a fake update. The malware downloaded from an external IP, staged customer data on the Desktop, and exfiltrated it via Outlook.

No rootkit was found. The legitimate PoS application was not malicious.

## 2. Lab 01 — Environment Setup

- Installed VirtualBox
- Installed Kali Linux `kali-linux-2025.1c-virtualbox-amd64` (Login: `kali` / `kali`)
- Set Shared Clipboard: Bidirectional, Increased Base + Video Memory
- Installed Volatility 3 dependencies:
  `sudo apt install -y python3-dev libpython3-dev python3-pip python3-setuptools python3-wheel`
  `python3 -m pip install -U distorm3 yara pycrypto pillow openpyxl ujson pytz ipython --break-system-packages`
  `git clone https://github.com/volatilityfoundation/volatility3.git`
- Verified: `python3 volatility3/vol.py -h`
- Loaded case data to `~/` (password: `infected`)

## 3. Lab 02 — Process Triage

Commands:
`windows.pslist`, `windows.pstree`, `windows.psxview`, `windows.cmdline`

Findings:
- `javaw.exe` = Legit PoS app `unicentaopos-3.91.2` — `-jar unicentaopos.jar`
- `OUTLOOK.EXE 3376` <- `explorer.exe 1836`
- `WINWORD.EXE 3740` + `notepad.exe 2700` opening `AllSafeCustomerData.txt`
- `psxview`: No hidden / unlinked processes — No rootkit

Conclusion: System was not rootkitted. Suspicious activity was user-level, not kernel-level.

## 4. Lab 03 — Phishing, Malware & Exfiltration

Commands:
`windows.malfind`, `windows.filescan`, `windows.dumpfiles`, `windows.netscan`, `strings memory.dmp`

### 4.1 Phishing
- Email from fake "Gideon": "Please install this update ASAP, it is critical..."
- Link: `http://54.84.237.92/allsafe_update.exe`

### 4.2 Malware Download
- `iexplore.exe 3208` downloaded file
- File: `allsafe_update[1].exe` in `Content.IE5\NEQ2CLDX\`
- `filescan` offset: `0x3e7ab038`
- `malfind` found injected strings in WINWORD memory

Note: `dumpfiles` returned empty — FileObject already closed/cached. Evidence still proven via `malfind + filescan + strings + netscan`.

### 4.3 Data Staging
- `C:\Users\Administrator\Desktop\AllSafeCustomerData.txt`
- `C:\Users\Administrator\Desktop\AllSafeCustomerData.csv`

### 4.4 Network / Exfiltration
- `10.1.1.10 -> 54.84.237.92:80 CLOSE_WAIT (iexplore)` — C2 / download
- `10.1.1.10 -> 10.1.1.3:80 ESTABLISHED (OUTLOOK)` — Exfil to mail server `ex01.allsafecybersec.local`
- Mailbox: `pos@allsafecybersec.com.ost`

## 5. Attack Timeline

1. Phishing email received (fake Gideon)
2. User clicks link → `allsafe_update.exe` downloaded
3. Malware executes → Customer data staged
4. Outlook sends staged data to external mail server

## 6. IOCs

| Type | Value |
| --- | --- |
| IP | `54.84.237.92` |
| URL | `http://54.84.237.92/allsafe_update.exe` |
| File | `allsafe_update[1].exe` |
| File | `AllSafeCustomerData.txt / .csv` |
| Host | `10.1.1.10` |
| Mail Server | `10.1.1.3` |
| Mailbox | `pos@allsafecybersec.com.ost` |

## 7. Response & Recommendations

**Immediate:**
- Isolate `10.1.1.10` from network
- Block `54.84.237.92` at firewall / proxy
- Reset `pos@allsafecybersec.com` password + enforce MFA
- Force password reset for all PoS users

**Hunt:**
- Search all PoS hosts for `allsafe_update*.exe` and `AllSafeCustomerData*`
- Check Outlook sent items and mail server logs for `10.1.1.3`
- Check proxy logs for `54.84.237.92`

**Prevent:**
- Phishing awareness training for PoS staff
- Block executable downloads from untrusted sites
- Application allow-listing on PoS hosts
- Alert on Outlook sending large attachments to external servers
- Notify affected customers per breach policy

## 8. Conclusion

Phishing remains the entry point. The attack was detected through memory forensics, not antivirus. Volatility 3 proved the full chain from email to exfiltration, even after the malware file was closed in memory.

---
*Evidence preserved in `memory.dmp` — Analysis done in Kali Linux with Volatility 3*
