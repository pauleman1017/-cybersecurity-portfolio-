# Paul Edetanlen

Aspiring Security Analyst | SOC | Cloud Security | DFIR & Memory Forensics | GRC | CISSP in Progress

## About Me

Cybersecurity student at Bowie State University with a focus on Security Operations (SOC), Cloud Security, DFIR, and GRC. Building hands-on labs in SIEM, AWS security, and Python automation to prepare for a SOC Analyst / Security Analyst role.

Currently studying for the CISSP and actively developing a cybersecurity portfolio with practical labs and detection projects.

## Projects

### 01 - SOC Home Lab (Wazuh SIEM)

- Deployed a SOC Home Lab with Wazuh SIEM, Sysmon, and Windows Event Logs.
- Built dashboards for Windows authentication, process execution, and network activity.
- Developed detection rules for brute force, suspicious process execution, and persistence.

-> [View Project](01-soc-home-lab/README.md)

### 02 - Cloud Security Audit (AWS)

- Performed an AWS security audit using the AWS CLI, AWS Config, and CIS Benchmark.
- Audited IAM policies, S3 bucket policies, CloudTrail, and GuardDuty.
- Identified misconfigurations and provided remediation recommendations.

-> [View Project](02-cloud-security-audit-aws/README.md)

### 03 - Phishing Analyzer (Python)

- Developed a Python script to analyze phishing emails and extract IOCs (URLs, IPs, and attachments).
- Used Python to parse email headers and detect phishing indicators.

-> [View Project](03-phishing-analyzer-python/README.md)

### 04 - AllSafe Memory Forensics (DFIR)

Investigated compromised PoS host `10.1.1.10` with Volatility 3. Found fake "Gideon" phishing email pushing `http://54.84.237.92/allsafe_update.exe`, traced download via `iexplore.exe`, identified staged customer data `AllSafeCustomerData.txt/.csv`, and proved exfil channel via Outlook to `10.1.1.3`. Ruled out rootkit via `psxview`.

-> [View Project](04-allsafe-memory-forensic/README.md)

## Skills

SIEM (Wazuh) | Log Analysis | Incident Response | Memory Forensics (Volatility 3) | MITRE ATT&CK | AWS Security | IAM | CloudTrail | GuardDuty | Python | GRC | CIS Benchmark
