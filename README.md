# CTF Writeups

My writeups for Hack The Box, TryHackMe and CTF challenges, written as I work toward offensive security and red teaming.

Each one covers recon, foothold, privilege escalation, and what I learned, including how a defender would catch or fix the issue.

> Hack The Box writeups are only published for **retired** machines, following HTB's rules. No flags or passwords for active content. Everything here was done on lab machines I was authorized to attack.

## Writeups

| Box / Challenge | Platform | OS | Difficulty | Key techniques |
|---|---|---|---|---|
| [Meow](htb/starting-point/meow.md) | HTB Starting Point | Linux | Very Easy | Telnet, blank root password |
| [Fawn](htb/starting-point/fawn.md) | HTB Starting Point | Unix | Very Easy | FTP anonymous login, nmap scripts |
| [Vulnerability Assessment](htb/academy/vulnerability-assessment.md) | HTB Academy | Windows / Linux | Module | Nessus, OpenVAS, credentialed scans, reporting |
| [File Transfers](htb/academy/file-transfers.md) | HTB Academy | Windows / Linux | Module | PowerShell, SMB, FTP, WebDAV, nc, scp, LOLBAS / GTFOBins, UA evasion |
| [Shells & Payloads](htb/academy/shells-and-payloads.md) | HTB Academy | Windows / Linux | Module | Reverse/bind shells, msfvenom, web shells, Tomcat WAR deploy, upload bypass, EternalBlue, TTY upgrades |
| [Using the Metasploit Framework](htb/academy/using-the-metasploit-framework.md) | HTB Academy | Windows / Linux | Module | Importing/porting modules, msfvenom, multi/handler, Local Exploit Suggester, local privesc, IDS/IPS/AV evasion, MSF6 |
| [Password Attacks](htb/academy/password-attacks.md) | HTB Academy | Windows / Linux | Module | John the Ripper, Hashcat, custom wordlists & rules, OSINT-targeted cracking, 2john protected files |

## Structure

```
htb/            Hack The Box machines (starting-point/, retired/) and Academy module notes (academy/)
thm/            TryHackMe rooms
ctf/            CTF event challenges
TEMPLATE.md     the format every writeup follows
methodology.md  my recon and privesc checklist
```

## Toolkit

nmap · ffuf / gobuster + SecLists · Burp Suite · netexec · linPEAS / winPEAS · GTFOBins
