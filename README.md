# nmaptask1
This task involved performing a network scan using Nmap, I performed the whole scan on Kali Linux to identify active hosts, open ports, and potential security risks within a /21 subnet (according to my IP address). 
TOOLS USED: -Kali Linux (OS)
Nmap (Network scanning)
Wireshark
Steps Performed-
->Installed Nmap using sudo apt install nmap
->Identified subnet as /21 using ip a
->Ping sweep to find live hosts:
  nmap: -sn 192.168.0.0/21 -oG ping_sweep.txt
  grep "Up" ping_sweep.txt | cut -d " " -f2 > live_hosts.txt
->TCP SYN scan on live hosts:
  nmap -sS -iL live_hosts.txt -T4 -oN syn_scan.txt
->Service version detection:
  nmap -sV -iL live_hosts.txt -T4 -oN service_scan.txt
