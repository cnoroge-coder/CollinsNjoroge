BASIC PENTESTING WRITEUP
CONTEXT
This is a writeup for a basic pentesting lab hosted on tryhackme.The assessment revealed critical security flaws that allowed an unauthorized attacker to gain access to the host server.Due to weak passwords and insecure storage of access keys.

 Scope & Methodology
Test was carried out on two machines to to unexpected interruptions
Target Host: 10.48.147.232 , 10.48.140.153 
Assessment Type: Black-Box Penetration Test

TOOLS USED:
Nmap: Network discovery and service version fingerprinting.
Dirsearch / Gobuster: Web application directory and path enumeration.
Smbclient: Server Message Block (SMB) share enumeration.
Hydra: Automated network login brute-forcing.
John the Ripper: Password hash and SSH passphrase cracking.



NMAP SERVICE ENUMERATION
Running a port scan to identify active services
The command ran was 

sudo nmap -sC -sV  10.48.140.153 



The scan showed 5 open ports.80-webserver , tomcat on 8080 , SMB on 139/445.
Port 80 was a place holder for a maintenance message.





Next a search to check if there were any hidden folders.

dirsearch -u http://10.65.139.250/ -w /usr/share/wordlists/dirb/common.txt

One folder named development was found


Upon accessing the folder two txt files are accessible.Reading the files showed a vulnerability in terms of weak passwords by a member of the organization



Since only her initial name is known a search for her name becomes the new objective.
A check on smb reveals a staff.txt file which reveals the users name as jan


A brute force attempt is made to try and guess the password from a wordlist .


The password is in the list and thus we gain access to the server via ssh.


With access to the server we do a search into the directory to try and find any useful information.

The .ssh folder and pass.bak stand out since they suggest a stored password.
We copied the private key attempted a crack from a wordlist and used the cracked passphrase to use kay’s account.
