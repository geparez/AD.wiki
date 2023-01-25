For at kunne udføre dette angreb, opretter jeg en share på DC (med navnet canyouopenme) som alle kan tilgå og dele filer på tværs af netværket. Jeg vil så benytte Responder (fra Impacket) i Kali linux (står på samme netværk med AD) og forsøge at stjæle DC-administratorens NTLMv2 hash hvis administratoren benytter denne share. Responder er en LLMNR, NBT-NS og MDNS poisoner. Den lytter til multicast NR-forespørgsler og, under de rigtige betingelser, forfalske et svar – dirigere offeret til den maskine, den kører på. Når et offer vil forsøge at oprette forbindelse til vores maskine, vil Responder udnytte forbindelsen til at stjæle legitimationsoplysninger og andre data.  

Poisoning med Responder. Responder fungerer ved at efterligne flere tjenester og tilbyde dem til netværket. Når et Windows-system er blevet narret til at kommunikere til responder via en af disse tjenester, eller når der søges efter et forkert UNC-sharenavn på LAN'et, vil Responderen svare på anmodningen, få fat i brugernavnet og adgangskoden og logge dem.

Jeg kører `sudo responder -I eth0 -wv` i Kali og venter… ( -wv starter WPAD Server med Force Basic Authentication og verbose)
Efter et styk tid logger  administratoren på domænkontrolleren  (ha ha ha) og klikker på canyouopen me. Mærkelig - det virker ikke - beder om login creditentials i stedet for. Administratoren prøver at logge på men kan ikke få adgang til mappen og se billedet af sin yndlings kat.

Jeg får hashværdien af administratorens adgangskode.
![image](https://user-images.githubusercontent.com/83780118/214573057-cf59b45e-ed80-46b1-b90c-c8cca958873a.png)

Jeg gemmer hashen i kerberoast.txt (der er også loglfil lavet af Responder) og benytter hashcat (fordi adminstratoren godt kan lige katte, man kan også benytte john) til at cracke adgangskoden - 123Qwerty!. Sjovt nok, dette kodeord findes ikke i rockyou.txt, så jeg skulle tilføje manuelt. Har ikke penge i budgetet til real brute force.

`hashcat -m 5600 kerberoast.txt /usr/share/wordlists/rockyou.txt`

![image](https://user-images.githubusercontent.com/83780118/214573913-f8586d9c-53a6-48b7-b3c5-efb57740226b.png)

Jeg udnytter mine nye creds og logger på DC – jeg er nt authority på domaincontrolleren!

`psexec.py ad.lab/Administrator:'123Qwerty!'@192.168.0.24`

![image](https://user-images.githubusercontent.com/83780118/214574224-a2e82f2b-5829-4e89-9c24-74b5820d3ff5.png)

Hvis man ikke kunne cracke kodeordet, kunne man stadivæk udføre pass-the-hash attack og komme videre i angrebet. 

Der er mange grunde til at dette her kunne lykkedes. Nogen af dem er:
* Det skulle ikke være muligt at koble en Kali maskine på virksomhendens netværk og på samme VLAN hvor DC er. Netværket burde være segmenteret og hvis man kunne få tilkoblet et netværkstik til Kali, skulle forbindelsen enten afvises eller koble til isoleret gæste netværk uden adgang til virksomhedens resourcer. 
* DC skall være i isoleret Tier 0, uden adgang til internet, shares osv.
* DC administrator adgangskode skal være 30+ tegn med store og små bogstaver, tal og specielle tegn
* DC administratoren som person, skal have en almindelig brugerkonto til daglig arbejde (og billeder af katten)
* Hvis man skal logge på DC, skal man kun gøre det fra Secure Admin Workstation (SAW) som slet ikke har internet forbindelse
* Administrator skal benytte multifactor login
* Netværkssikkerhedsovervågning (NSM) vil opfange og markere almindelig tekstgodkendelsesforsøg og WPAD. Hosts bør overvåges for trafik på LLMNR- og NBT-NS-porte (UDP 5355 og 137), hændelseslogfiler med hændelses-id'er 4697 og 7045 (relevant for relæangreb) og ændringer i registreringsdatabasen DWORD EnableMulticast under HKLM\Software\Policies\Microsoft\Windows NT\DNSClient.
* hostbaserede sikkerhedsprodukter kan bruges til at blokere LLMNR-, NBT-NS- og mDNS-trafik
* LLMNR og NBT-NS kan nemt udnyttes af Responder. Virksomhenden må overveje at deaktivere dem
* SMB signing kan bruges til at forhindre NTLM-relæangreb ved digitalt at signere de overførte data



