**I etapp võib puududa kasutajaliidese kaudu võimalus tõlkemälusid hallata, piisab kui käsitsi võimalus (välise tõlkemälude haldusvahendiga TM ette valmistada) TM üles laadida**

# Tõlkemälu lisamise protsessi nõuded

[TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058) Tõlkemälusid peab saama üles laadida. Peab olema võimalik üles laadida tõlkemälusid vähemalt järgmistes formaatides:

txt, 
tmx, 
xlf, 
sdlxliff, 
sdltm, 
txml, 
ttx, 
tmw.  

**I etapp tuleb tmx formaat, versioon 1.4, kõik muud formaadid lähevad II + etappi**

[TB-TP-060](https://wiki.rik.ee/requirements/KT/TB-TP-060) Tõlketellimuse tõlkimisel peab olema võimalik luua uus tõlkemälu tõlgitud tõlketellimuse põhjal (näiteks kasutajale on kuvatud valik „loo uus tõlkemälu selle tõlketellimuse põhjal“).

[TB-TP-061](https://wiki.rik.ee/requirements/KT/TB-TP-061) Tõlketellimuse tõlkimisel täiendatakse automaatselt tõlkimiseks kasutatavat tõlkemälu.

[TB-TP-062](https://wiki.rik.ee/requirements/KT/TB-TP-062) Uue tõlkemälu lisamisel peab olema võimalik määrata vähemalt järgmised parameetrid:

tõlkemälu valdkond;

keelesuunad;

faili nimi (peab olema võimalik täpsustada faili nime);

tõlkemälu kasutamise põhimõtted:

avalik tõlkemälu ehk kõigile kasutamiseks kättesaadav;

piiratud tõlkemälu ehk jagatud teatud kasutajatega (peab olema võimalik valida kasutajaid, kellega tõlkemälu jagatakse – kas isikuliselt või asutusepõhiselt).

# [TP-TMH](https://wiki.rik.ee/requirements/KT/TP-TMH) - Tõlkemälude haldamine

**Tõlkemälude loomine, muutmine, kehtetuks tunnistamine, muudatusettepanekute aktsepteerimine. Lisaks toimub haldamise raames tõlkemälude valdkondadesse jaotamine. Tõlkemälude haldamisega tegeleb tõlkemälude haldur (omanik).**

Tõlkemälude haldamise põhifunktsionaalsus on II + etapis, I etapp teeme minimaalse vajaliku süsteemi toimimiseks:


[TB-TP-034](https://wiki.rik.ee/requirements/KT/TB-TP-034) Tõlkemälusid peab saama lisada/muuta/muuta kehtetuks või aktsepteerida tõlkemälu uuendamise ettepanekuid. Vaja ilmselt osadeks teha see nõue: Süsteemihaldur saab lisada I etapis (kasutajaliidese kaudu ei saa lisada)

[TB-TP-035](https://wiki.rik.ee/requirements/KT/TB-TP-035) Tõlkemälus peavad olema nähtavad vähemalt järgmised andmed:

tõlkesegmendid lähte- ja sihtlausetega,

segmendi koostamise kuupäev,

koostaja andmed,

viimane muutmisaeg.           

[TB-TP-036](https://wiki.rik.ee/requirements/KT/TB-TP-036) Tõlkemälu saab uuendada ainult vastava tõlkemälu haldur (omanik). Lisatud: Asutuse peakasutaja saab uuendada olemasolevat mälu. Tõlketöö käigus uueneb peale iga kasutuskorda (kasutajaliidese kaudu)

[TB-TP-037](https://wiki.rik.ee/requirements/KT/TB-TP-037) Tõlkemälusid peab saama luua nii kasutaja, asutuse, valitsemisala kui ka kõikide kasutajate jaoks. Lisatud: See on I etapp ainult peakasutaja õigus. Kas kasutaja luua saab, aga muuta, jagada ei saa?

[TB-TP-038](https://wiki.rik.ee/requirements/KT/TB-TP-038) Tõlkemälusid peab saama jagada erinevate parameetrite alusel:

valdkonnad (võimalikud valdkonnad kirjeldatud siin: [Tõlkemälude valdkonnad - Keskne tõlkekeskkond - RIK Avalik Conflu](https://wiki.rik.ee/pages/viewpage.action?pageId=82483670))

keelesuunad (võimalikud keelesuunad kirjeldatud siin: [Keelesuunad - Keskne tõlkekeskkond - RIK Avalik Conflu](https://wiki.rik.ee/display/KT/Keelesuunad))

projektid (kasutaja loodud projektide nimekirjast)

**kui mälu luuakse siis defineerid keelesunand jne, tuleb CAT toolist kaasa, aga pole otsitav kasutajaliidesest - etapp II**

[TB-TP-039](https://wiki.rik.ee/requirements/KT/TB-TP-039) Tõlkemällu peab olema võimalik salvestada kõik segmendid, juhul kui neid on tõlgitud mitut moodi.

# Tõlkemälude valdkonnad I etapis

Nimekirjas on välja toodud Eesti ministeeriumid ning nende tegevusvaldkonnad, mis võivad sobida tõlkemälude valdkondadeks.

### Haridus- ja teadusministeerium:

haridus,

teadus,

arhiivindus

noorte- ja keelepoliitika.

### Justiitsministeerium:

õiguspoliitika,

kriminaalpoliitika,  

seadusetõlked

### Rahandusministeerium:

eelarvepoliitika;

maksu- ja tollipoliitika;

riiklik statistika;

riigiraamatupidamine;

finants- ja kindlustuspoliitika;

kinnisvara- ja osaluspoliitika.

### Siseministeerium:

avalik kord ja sisejulgeolek;

kriisireguleerimine ja päästetööd;

piirivalve;

kodakondsuse, rände- ja identiteedihaldus;

rahvastiku- ja perepoliitika;


**Nimekiri ei ole lõplik ning võib täieneda vastavalt vajadustele. Kõik nimetatud valdkonnad võivad omakorda jaguneda ka alavaldkondadeks.**

