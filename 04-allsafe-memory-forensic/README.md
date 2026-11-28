# 04 — AllSafe PoS Compromise | Memory Forensics (CySER Workshop)

**Host:** `10.1.1.10` | **Tools:** Kali Linux 2025.1c, VirtualBox, Volatility 3 | **Image:** `memory.dmp`

### Attack Chain
Phishing → Malware Download → Data Staging → Exfiltration

### Lab 01 — Setup
VirtualBox + Kali `kali-linux-2025.1c-virtualbox-amd64`, installed Volatility 3 from `github.com/volatilityfoundation/volatility3`, loaded case data (password: `infected`)

### Lab 02 — Triage
`pslist`, `pstree`, `psxview`, `cmdline` — No hidden process. Legit PoS app `unicentaopos-3.91.2` via `javaw.exe`. `WINWORD` + `notepad` opening `AllSafeCustomerData.txt`

### Lab 03 — Investigation
`malfind`, `filescan`, `netscan`, `strings`
- Phishing email from fake "Gideon": "Please install this update ASAP..."
- URL: `http://54.84.237.92/allsafe_update.exe`
- Download: `iexplore.exe 3208` -> `allsafe_update[1].exe` in `Content.IE5\NEQ2CLDX\`
- Network: `10.1.1.10 -> 54.84.237.92:80 CLOSE_WAIT`
- Staging: `C:\Users\Administrator\Desktop\AllSafeCustomerData.txt/.csv`
- Exfil: `OUTLOOK.EXE -> 10.1.1.3:80 ESTABLISHED`, mailbox `pos@allsafecybersec.com.ost`

### IOCs
`54.84.237.92` | `http://54.84.237.92/allsafe_update.exe` | `allsafe_update[1].exe` | `AllSafeCustomerData.txt/.csv`

### Response
Isolate host, block `54.84.237.92`, reset `pos@` creds + MFA, hunt other PoS hosts, notify customers.

### Skills
Memory Forensics, Malware Analysis, Phishing Investigation, IOC Extraction, Incident Response
