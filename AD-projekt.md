# The LAB

![image](https://user-images.githubusercontent.com/83780118/214312412-ee3939bb-9012-468c-b4cc-3ad9d92b0ba9.png)

Der er en hypervisor type 1 – Proxmox, der kører på en gammel bærbar PC. Den har 2 DC installeret til ad.lab domænet. Og så er der en hypervisor type 2 – VMWare Workstation Pro der kører på bærbar PC med Windows 11. Der er installeret 2 workstation der er koblet til ad.lab domænet og Kali Linux som hacker station.

Oprettet AD med script [vulnad.ps1](https://github.com/WazeHell/vulnerable-AD) som opretter følgende:
100 brugere
3 slags grupper:
high – Office Admin, IT Admins og Executives
middle – Senior management, Project Management
normal – marketing, sales og accounting

![image](https://user-images.githubusercontent.com/83780118/214314539-06a35319-56f6-4690-aadd-61fbef7b3c0d.png)


Tilføj domæn nummer 2. Installeret fra DC template. Kør sysprep delegate for at skifte SID, ellers får du ballade. 

Sådan tilknytter man de 2 workstationer domænet ad.lab:
Log på hver maskine og angiv DC ip-adressen som DNS under IPv4 opsætningerne af netværket. Derefter søg efter domain i windows søgfeltet, vælg access work or school. Klik connect, vælg Join this device to a local Active Directory domain. Skriv domænnavn ad.lab og bekræft med admin login. Done. Tjek om  domænbrugere kan logge på.


Så er du klar – god hacking!