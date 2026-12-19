# Walkthroughs

HTB and security machine walkthroughs by **Nab6eel**. Published versions of
these writeups live on the research site at
<https://nab6eel.github.io/> under the Walkthroughs category.

## Contents

- [Expressway (HTB Linux, Easy)](expressway/README.md): UDP/IKE enumeration,
  PSK hash cracking, SSH access, and sudo CVE-2025-32463 privilege escalation
  to root. [Published writeup](https://nab6eel.github.io/htb-expressway-linux-writeup/)
- [TwoMillion (HTB Linux, Easy)](twomillion/README.md): invite code generation,
  API admin escalation, VPN command injection, and OverlayFS CVE-2023-0386
  privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-twomillion-linux-writeup/)
- [Conversor (HTB Linux, Easy)](conversor/README.md): XSLT RCE via lxml, cronjob exploitation, MD5 hash cracking, and needrestart CVE-2024-48990 privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-conversor-linux-writeup/)
- [Gavel](https://github.com/Nab6eel/walkthroughs/tree/main/gavel): Git exposure via .git directory, PDO prepared statement SQL injection, bcrypt hash cracking, admin panel RCE, and gavel-util php.ini privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-gavel-linux-writeup/)
- [Browsed](https://github.com/Nab6eel/walkthroughs/tree/main/browsed): Bash arithmetic injection RCE via /routines endpoint, Chrome extension CORS bypass for SSRF to localhost, and Python bytecode cache poisoning for root privilege escalation. [Published writeup](https://nab6eel.github.io/htb-browsed-linux-writeup/)
- [Facts](https://github.com/Nab6eel/walkthroughs/tree/main/facts): Camaleon CMS LFI via CVE-2024-46987, SSH key cracking with John, and facter GTFOBins privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-facts-linux-writeup/)
- [Pterodactyl](https://github.com/Nab6eel/walkthroughs/tree/main/pterodactyl): Pterodactyl Panel CVE-2025-49132 PHP deserialization RCE, MariaDB credential access, and udisksd/libblockdev CVE-2025-6018/6019 privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-pterodactyl-linux-writeup/)
- [WingData](https://github.com/Nab6eel/walkthroughs/tree/main/wingdata): Wing FTP Server CVE-2025-47812 RCE, SHA256 salted hash cracking, and tar symlink backup script vulnerability (CVE-2025-4138/CVE-2025-4330) privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-wingdata-linux-writeup/)
- [Interpreter](https://github.com/Nab6eel/walkthroughs/tree/main/interpreter): Mirth Connect CVE-2023-43208 Java deserialization RCE, MariaDB credential access, Java keystore password decryption, PBKDF2 hash cracking, and Flask eval SSTI privilege escalation to root. [Published writeup](https://nab6eel.github.io/htb-interpreter-linux-writeup/)
- [Principal](https://github.com/Nab6eel/walkthroughs/tree/main/principal): pac4j-jwt CVE-2026-29000 authentication bypass via forged JWE token, JWT signing key exposure, SSH CA key compromise, and root access via signed SSH certificate. [Published writeup](https://nab6eel.github.io/htb-principal-linux-writeup/)
- [Kobold](https://github.com/Nab6eel/walkthroughs/tree/main/kobold): MCPJam Inspector CVE-2026-23744 RCE via /api/mcp/connect, docker group privilege escalation, and docker escape to root. [Published writeup](https://nab6eel.github.io/htb-kobold-linux-writeup/)

## Windows AD machines

- [Puppy (HTB Windows AD, Medium)](puppy/README.md): HTB Puppy writeup: AD enumeration with SMB and BloodHound, password spraying, KeePassXC database cracking, account activation, DPAPI masterkey recovery and DCSync. [Published writeup](https://nab6eel.github.io/puppy/)
- [Dark Zero (HTB Windows AD, Hard)](darkzero/README.md): HTB Dark Zero writeup: MSSQL xp_cmdshell revshell, CVE-2024-30088 local privilege escalation, mimikatz, Rubeus ticket abuse and Impacket secretsdump to root. [Published writeup](https://nab6eel.github.io/darkzero/)
- [Signed (HTB Windows AD, Medium)](signed/README.md): HTB Signed writeup: MSSQL enumeration from starting scott credentials, mssqlsvc hash cracking, SID enumeration, Kerberos ticketing and xp_cmdshell to root. [Published writeup](https://nab6eel.github.io/signed/)
- [Baby (HTB Windows AD, Easy)](baby/README.md): HTB Baby writeup: LDAP enumeration, SMB password change, SeBackupPrivilege escalation, secretsdump, diskshadow/robocopy ntds.dit extraction and Evil-WinRM to root. [Published writeup](https://nab6eel.github.io/baby/)
- [Cicada (HTB Windows AD, Easy)](cicada/README.md): HTB Cicada writeup: guest SMB access, rid bruteforcing, password spraying, SMB share enumeration, Evil-WinRM shell, SeBackupPrivilege escalation and secretsdump. [Published writeup](https://nab6eel.github.io/cicada/)
- [Voleur (HTB Windows AD, Medium)](voleur/README.md): HTB Voleur writeup: starting ryan.naylor credentials, BloodHound, Kerberos tickets, SMB share enumeration, office2john cracking, targeted Kerberoasting, RunasCs privesc, DPAPI, Jeremy SMB, SSH id_rsa and DC backup secretsdump. [Published writeup](https://nab6eel.github.io/voleur/)
- [Driver (HTB Windows, Easy)](driver/README.md): HTB Driver writeup: default admin credentials, SCF file capture with Responder, Evil-Winrm and Meterpreter, local exploit suggester and ricoh_driver_privesc to ROOT. [Published writeup](https://nab6eel.github.io/driver/)
- [RustyKey (HTB Windows AD, Hard)](rustykey/README.md): HTB RustyKey writeup: starting rr.parker credentials, rustscan/nmap/dig, Kerberos, SMB shares/users, RustHound, kerberoasting/time roasting, hash cracking, IT-computer3, BloodyAD shadow credentials, pywhisker, RunasCs, CLSID COM hijacking and RBCD to SYSTEM. [Published writeup](https://nab6eel.github.io/rustykey/)
- [Certified (HTB Windows AD, Medium)](certified/README.md): HTB Certified writeup: starting judith.mader/judith09 credentials, RustScan/nmap/dig/SMB, BloodHound, owneredit, dacledit, AddGroupMember, bloodyAD shadow credentials, PKINIT gettgtpkinit, management_svc shell, ca_operator password change and certipy-ad ESC9 to root. [Published writeup](https://nab6eel.github.io/certified/)
- [Eighteen (HTB Windows AD, Easy)](eighteen/README.md): HTB Eighteen writeup: starting kevin credentials, rustscan/nmap, HTTP account registration, MSSQL impersonation of appdev, users table hash cracking, password spray, shell as adam.scott, SharpHound AV checks, BadSuccessor CVE-2025-53779, Chisel and BloodyAD to SYSTEM. [Published writeup](https://nab6eel.github.io/eighteen/)
- [MonitorsFour (HTB Windows AD, Easy)](monitorsfour/README.md): HTB MonitorsFour writeup: rustscan/nmap, Cacti CVE-2025-24367 exploitation, subdomain enumeration, MariaDB and Docker API abuse, container escape and final shell. [Published writeup](https://nab6eel.github.io/monitorsfour/)
- [Forest (HTB Windows AD, Easy)](forest/README.md): HTB Forest writeup: rustscan/nmap, null-auth SMB/LDAP enumeration, users and rid bruteforce, BloodHound, AS-REP roasting, John the Ripper on svc-alfresco, Evil-WinRM, BLOODY AD group member additions and psexec to Administrator. [Published writeup](https://nab6eel.github.io/forest/)

- [Overwatch (HTB Windows AD, Medium)](overwatch/README.md): HTB Overwatch writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/overwatch/)
- [VulnCicada (HTB Windows AD, Medium)](vulncicada/README.md): HTB VulnCicada writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/vulncicada/)
- [EscapeTwo (HTB Windows AD, Easy)](escapetwo/README.md): HTB EscapeTwo writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/escapetwo/)
- [Authority (HTB Windows AD, Medium)](authority/README.md): HTB Authority writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/authority/)
- [TombWatcher (HTB Windows AD, Easy)](tombwatcher/README.md): HTB TombWatcher writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/tombwatcher/)
- [Retro (HTB Windows AD, Easy)](retro/README.md): HTB Retro writeup: enumeration, AD attacks, privilege escalation and root. [Published writeup](https://nab6eel.github.io/retro/)
