# PenetrationTestingToolkit

COMPANY: CODETECH IT SOLUTIONS
NAME:Rahman Fayid PM
Intern ID:CTO4DZ2301
DOMAIN: Cyber Security And Ethical Hacking 
DURATION: 4 WEEKS 
MENTOR: NEELA SANTOSH

# 🛡️ Pentest Toolkit – Developed with 🖤 by Fayid

A multifunctional **Python-based penetration testing toolkit** for ethical hackers and security researchers.  
It provides modules for **scanning, enumeration, brute-forcing, exploitation testing, and sniffing**.  

---

## 🚀 Features

- **Port Scanner** → Multi-threaded scanner for detecting open ports (1–1024 or custom range).  
- **Generic Brute Forcer** → Threaded brute-force testing using a given wordlist. *(placeholder demo, not tied to a specific service)*  
- **SSH Brute Forcer** → Attempts SSH password cracking using `paramiko`.  
- **Service Banner Grabber** → Collects banners from common services (21, 22, 25, 80, 443, etc.).  
- **Directory Enumerator** → Finds hidden files/directories on web servers using wordlists.  
- **Password Hash Cracker** → Supports **MD5** and **SHA1** cracking with wordlists.  
- **SQL Injection Tester** → Sends common SQLi payloads to test for potential vulnerabilities.  
- **Packet Sniffer** → Uses `tcpdump` to capture packets on a chosen interface.  
- **Colored CLI & Interactive Menu** → Clean UI powered by `colorama`.  

---

You’ll see an interactive menu:

🛡️ Developed with 🖤 by Fayid

Select an option:
1. Port Scanner
2. Brute Forcer (Generic Placeholder)
3. Service Banner Grabber
4. Directory/File Enumerator
5. Password Hash Cracker
6. SQL Injection Tester
7. Packet Sniffer
8. SSH Brute Forcer
0. Exit

Example: Port Scan
Target IP or hostname: scanme.nmap.org
Ports (comma-separated, leave blank for 1-1024): 22,80,443

Example: Directory Enumeration
Target URL (e.g., http://example.com): http://testphp.vulnweb.com
Wordlist file path: wordlists/common.txt

Example: Hash Cracking
Hash to crack: 5f4dcc3b5aa765d61d8327deb882cf99
Hash type (md5/sha1): md5
Wordlist file path: rockyou.txt


⚠️ Disclaimer

This toolkit is built for educational and ethical penetration testing only.
Do not use it on systems you don’t own or don’t have explicit permission to test.
The author takes no responsibility for misuse
