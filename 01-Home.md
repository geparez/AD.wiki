AD fungerer som en centraliseret sikkerhedsstyringsløsning, der huser alle netværksressourcer. Formålet med Active Directory er at gøre det muligt for organisationer at holde deres netværk sikkert og organiseret uden at skulle bruge for store it-ressourcer. Det er også nødvendigt for at administrere sikkerhedsgodkendelse, fordi kun autoriserede brugere kan logge på netværkscomputere. Stort set alle mellem og større virksomheder benytter AD.  AD er dog meget kompleks. Når det kommer til implementering af AD, er der ikke blevet tænkt meget over, hvordan man giver adgang til selve AD-en, domænecontrollere (DC'er) og andre følsomme assets. Det er almindeligt at finde it-support personale med domæneadministratorrettigheder, domæneadministratorkonti, der bruges til at logge ind på brugernes pc'er, og administrative brugerkonti og adgangskoder, der deles på tværs af flere enheder.
Jeg vil leje lidt med AD og prøve at angribe, bare for sjovt. Jeg vil så prøve at mitigere og så penteste igen. 
Formålet for et hackerangreb over AD er at blive DC administrator. Typisk vej er følgende:
* Ikke-følsom konto åbner e-mail eller åbner den vedhæftede fil
* Brugerens computer er kompromitteret, angriberen har adgang til computeren.
* Fra den første kompromitterede computer begynder laterale bevægelser
* Privilegeret konto kompromitteret
* DC kompromitteret og hackeren fik administratortilladelser

