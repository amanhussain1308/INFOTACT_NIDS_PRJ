🚀 Project 1 — Network Intrusion Detection System (NIDS)

This repository provides a fully functional proof of concept (PoC) for setting up a Snort-powered Network Intrusion Detection System (NIDS), developed as part of a cybersecurity internship project. It showcases the detection of various network intrusion attempts through custom Snort rule creation, accompanied by comprehensive documentation and a presentation explaining the entire process.

It includes:

- Snort **custom rules** for ICMP, Nmap scans, SSH/FTP brute-force.
- A **step-by-step guide** to reproduce the PoC.
- Final **report (DOCX)**
- Evidence folder for storing your screenshots and logs.

> Target: Ubuntu Server (Snort) — Attacker: Kali Linux (Nmap, Hydra, curl) 

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📍 Project Overview

    -Target Machine (Ubuntu Server):** Runs Snort IDS
    -Attacker Machine (Kali Linux):** Runs attack tools (Nmap, Hydra, Curl)
    -Network Setup:** VMware, Bridged Network mode
    -Detection Engine:** Snort 2.x (installed via apt)

   The goal is to configure Snort with **custom rules** to detect:  
    ✔️ ICMP Pings  
    ✔️ Nmap Scans (SYN, FIN, Xmas)  
    ✔️ SSH Brute-Force Attempts  
    ✔️ FTP Brute-Force Attempts

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📂 Repository Structure

NIDS-Project/
├─ README.md
├─ rules/
│  └─ local.rules
├─ scripts/
│  ├─ snort_console.sh
├─ evidence/          # put your screenshots/logs here
├─ LICENSE
└─ docs/
   ├─ NIDSReport.pdf

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🛠️ Setup Instructions

  1️⃣ On Target (Ubuntu Server)

     bash
     # Install Snort & services
       sudo apt update
       sudo apt install -y snort 
       sudo apt install -y openssh-server  
       sudo apt install -y vsftpd

     # Enable required services
       sudo systemctl enable --now ssh vsftpd

     # Verify interface and IP
       ip addr and ifconfig


  2️⃣ On Attacker (Kali Linux)

    bash
    # Install attack tools
      sudo apt update && sudo apt install -y nmap hydra 

  3️⃣ Deploy Custom Rules

     Copy `rules/local.rules` into Snort rules directory on **Ubuntu**:

    bash
     sudo cp ./rules/local.rules /etc/snort/rules/local.rules

    Restart Snort with new rules:

    bash
     sudo snort -A console -q -c /etc/snort/snort.conf -i <INTERFACE>

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 (1) ICMP

    -Attacker: 'ping <TARGET_IP>'
    -Expected: 'Snort alert `ICMP test'

 (2) Nmap scans

    -Attacker: 'nmap -sS <TARGET_IP>', 'nmap -sF <TARGET_IP>', 'nmap -sX <TARGET_IP>'
    -Expected: 'Nmap SYN/FIN/Xmas Scan' alerts

 (3) SSH brute-force

    -Target: ensure SSH running ('systemctl status ssh')
    -Attacker: 'echo "password123\nadmin\nroot\n123456\nqwerty\" > pass.txt'
    -Then 'hydra -l non_existent_user -P pass.txt ssh://<TARGET-IP>'
    -Expected: 'SSH Brute-Force Attempt Detected'   

 (4) FTP brute-force

    -Target: install 'vsftpd' and run
    -Attacker: 'hydra -l non_existent_user -P pass.txt ssh://<TARGET-IP>'
    -Expected: 'FTP Brute-Force Attempt Detected'

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 🔍 Attack Scenarios & Detection Rules

   📡 ICMP Ping Detection

       -Rule:
        snort
        alert icmp any any -> $HOME_NET any (msg:"ICMP test"; sid:1000000; rev:1;)
  
       -Command (Kali):
        bash
        ping <TARGET_IP>
  
       -Expected Alert:  
        ICMP test` in Snort console


 🔎 Nmap Scan Detection

    -Rules:
     snort
     alert tcp any any -> $HOME_NET any (msg:"Nmap SYN Scan"; flags:S; flow:stateless; sid:1000001; rev:1;)
     alert tcp any any -> $HOME_NET any (msg:"Nmap FIN Scan"; flags:F; flow:stateless; sid:1000002; rev:1;)
     alert tcp any any -> $HOME_NET any (msg:"Nmap Xmas Scan"; flags:FPU; flow:stateless; sid:1000003; rev:1;)
  
    -Commands (Kali):
     bash
     nmap -sS <TARGET_IP>
     nmap -sF <TARGET_IP>
     nmap -sX <TARGET_IP>
  
    -Expected Alerts:  
     'Nmap SYN Scan', 'Nmap FIN Scan', 'Nmap Xmas Scan'


 🔐 SSH Brute-Force Detection

    -Rule:
     snort
     alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute-Force Attempt Detected";
     flow:to_server,established; detection_filter:track by_src, count 5, seconds 60;
     sid:1000002; rev:1;)
  
    -Commands (Kali):
     bash
      echo "password123
            nadmin
            nroot
            n123456
            nqwerty" > pass.txt
      hydra -l non_existent_user -P pass.txt ssh://<TARGET-IP>
  
    -Expected Alert:  
      'SSH Brute-Force Attempt Detected'

---

 📁 FTP Brute-Force Detection 

    -Rule:
      snort
       alert tcp any any -> $HOME_NET 21 (msg:"FTP Brute-Force Attempt Detected";
       flow:to_server,established; detection_filter:track by_src, count 5, seconds 60;
       sid:1000002; rev:1;)
  
    -Command (Kali):
      bash
       hydra -l non_existent_user -P pass.txt ssh://<VM_IP>
  
    -Expected Alert:  
     'FTP Brute-Force Attempt Detected'

---

 📝 Logging & PCAP Evidence

    Enable logging:
     bash
      sudo snort -A fast -q -c /etc/snort/snort.conf -i <INTERFACE> -l /var/log/snort
      tail -f /var/log/snort/alert

    Optional: Capture traffic in PCAP for Wireshark analysis:

     bash
      sudo tcpdump -i <INTERFACE> -w /tmp/nids_test.pcap

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 📸 Proof of Concept (PoC) — What to Capture

   - Ubuntu Snort console showing alerts for each test (ICMP, Nmap, SSH, FTP)
   - Attacker commands (Kali terminal) proving attack launched
   - Snort logs in `/var/log/snort/alert`
   - (Optional) PCAP file from tcpdump

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 📑 Deliverables

    ✔️ Report (pdf) → `/docs/NIDSReport.pdf`  
    ✔️ GitHub Repo  → contains rules, scripts, docs, and placeholders for screenshots/logs

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 📝 Notes

    - Replace `<INTERFACE>` with your Network Interface (e.g., `enp0s3` / `eth0`). Check with `ip addr or ifconfig`.
    - Replace `<TARGET_IP>` with the Ubuntu VM IP.
    - All rules use SIDs in the 1000000+ local range.
    - This repo includes minimal helper scripts in `scripts/`.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 ⚖️ License

     This project is licensed under the **MIT License**.  
     Feel free to use, modify, and share with attribution.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 🙌 Acknowledgements

   - Snort IDS (Cisco/Talos)
   - Kali Linux tools (Nmap, Hydra)
   - Ubuntu Server
   - Internship project guidelines
