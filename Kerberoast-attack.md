For at kunne udføre dette angreb, opretter jeg en share på DC (med navnet canyouopenme) som alle kan tilgå og dele filer på tværs af netværket. Jeg vil så benytte Responder (fra Impacket) i Kali linux (står på samme netværk med AD) og forsøge at stjæle DC-administratorens NTLMv2 hash hvis administratoren benytter denne share. Responder er en LLMNR, NBT-NS og MDNS poisoner. Den lytter til multicast NR-forespørgsler og, under de rigtige betingelser, forfalske et svar – dirigere offeret til den maskine, den kører på. Når et offer vil forsøge at oprette forbindelse til vores maskine, vil Responder udnytte forbindelsen til at stjæle legitimationsoplysninger og andre data.  

Jeg kører `sudo responder -I eth0 -wv` i Kali og venter…
Efter et styk tid logger  administratoren på domænkontrolleren  (ha ha ha) og klikker på canyouopen me. Mærkelig - det virker ikke, administratoren kan ikke få adgang til mappen og se billedet af sin yndlings kat.

Jeg får hashværdien af administratorens adgangskode.
![image](https://user-images.githubusercontent.com/83780118/214573057-cf59b45e-ed80-46b1-b90c-c8cca958873a.png)

Jeg gemmer hashen i kerberoast.txt og benytter hashcat (fordi adminstratoren godt kan lige katte, man kan også benytte john) til at cracke adgangskoden - 123Qwerty!. Sjovt nok, dette kodeord findes ikke i rockyou.txt, så jeg skulle tilføje manuelt. Har ikke penge i budgetet til real brute force.

`hashcat -m 5600 kerberoast.txt /usr/share/wordlists/rockyou.txt`

![image](https://user-images.githubusercontent.com/83780118/214573913-f8586d9c-53a6-48b7-b3c5-efb57740226b.png)

Jeg udnytter mine nye creds og logger på DC – jeg er nt authority på domaincontrolleren!

`psexec.py ad.lab/Administrator:'123Qwerty!'@192.168.0.24`

![image](https://user-images.githubusercontent.com/83780118/214574224-a2e82f2b-5829-4e89-9c24-74b5820d3ff5.png)

Hvis man ikke kunne cracke kodeordet, kunne man stadivæk udføre pass-the-hash attack og komme videre i angrebet. 

Der er mange grunde til at dette her kunne lykkedes. Nogen af dem er:
* Det skulle ikke være muligt at koble en Kali maskine på virksomhendens netværk og på samme VLAN hvor DC er. Netværket burde være segmenteret og hvis man kunne få tilkoblet et netværkstik til Kali, skulle forbindelsen enten afvises eller koble til isoleret gæste netværk uden adgang til virksomhedens resourcer. 
* DC skall være i isoleret Tier 0, uden adgang til internet, shares osv.
* DC administrator adgangskode skal være 20+ tegn med store og små bogstaver, tal og specielle tegn
* DC administratoren som person, skal have en almindelig brugerkonto til daglig arbejde (og billeder af katten)

