**Tõlketeenuse tellimine:**

[TB-TT-001](https://wiki.rik.ee/requirements/KT/TB-TT-001) Tellimuse esitamiseks tuleb täita tellimuse vorm. Vormil peavad olema järgmised andmeväljad: vt [2021-04-07 Ideatsioon N4 - Keskne tõlkekeskkond - RIK Avalik Conflu](https://wiki.rik.ee/display/KT/2021-04-07+Ideatsioon+N4) ptk 1.4.4. Tõlketeenuse tellimine p.2.

[Figma link](https://www.figma.com/proto/J7c9Y6btREWWmULSNqxVuX/RIK-%2F-Webapp-v2?page-id=31%3A0&node-id=1331%3A7680&viewport=-299%2C1101%2C0.11313752084970474&scaling=scale-down)

[TB-TT-003](https://wiki.rik.ee/requirements/KT/TB-TT-003) Peab olema võimalik seadistada tõlketeenuse tellimise töövoogu (kirjeldatud TO-BE tugiprotsessi [TP-TS](https://wiki.rik.ee/requirements/KT/TP-TS) nõuetes alates [TB-TP-024](https://wiki.rik.ee/requirements/KT/TB-TP-024) kuni [TB-TP-033](https://wiki.rik.ee/requirements/KT/TB-TP-033) ):

osalejate lisamine/eemaldamine (osaleb ainult tellija või tellija ja tõlkekorraldaja);

sammude lisamine/eemaldamine (näiteks kõik tellimused saadetakse tõlkebüroole ja majasisese tegevuse sammud ei ole vajalikud).

Vt punkt 4 “Töövoogude seadistamine“→ vaja täpsustada mida täpselt silmas peeti, ilmselt II etapp. **Esimeses etapis me ei lase kasutajal kasutajaliidese kaudu töövoogusid muuta. Luuakse eelseadistatud töövood ja kasutaja saab nende vahel valida.**

[TB-TT-004](https://wiki.rik.ee/requirements/KT/TB-TT-004) Tõlketellimusest ja tellimuse tööst peab saama loobuda. Loobumise korral:

tuleb täita loobumise vorm (vt peatükk 1.1.6 "Tõlketellimusest loobumise vorm");

süsteem määrab tellimuse staatuseks "Tühistatud";

tellijale saadab süsteem teavituse, et tellimus on tühistatud.

[TB-TT-005](https://wiki.rik.ee/requirements/KT/TB-TT-005) Tõlkekorraldaja peab saama tõlketellimust kinnitada. Kinnitamise korral:

süsteem määrab tellimuse staatuseks "Registreeritud";

tellijale saadab süsteem teavituse, et tellimus on registreeritud.

[TB-TT-006](https://wiki.rik.ee/requirements/KT/TB-TT-006) Süsteem peab hindama tellimust automaatselt. Hindamine toimub järgmiste kriteeriumite alusel:

tähemärkide arv/minutite arv;

ühe lehekülje/minuti maksumus;

sõnade arv;

tähtaeg/kellaaeg;

vajalikud keelesuunad.

1 tõlkelehekülg = 1800 tähemärki koos tühikutega.

Hindamise tulemuseks on tellimuse eeldatav maksumus.

Hinna arvutamise reeglid: lk arv (minutite arv) x lk maksumus (minuti maksumus) sõltuvalt keelesuunast.

Maksumuse arvutamisel peab saama valida, milliste parameetrite alusel toimub arvutamine (sõnade arv, minutid, tähemärkide arv vms).

Maksumuse arvutamisel peab saama määrata, mitu protsenti hinnast läheb arvesse sõltuvalt tekstianalüüsi tulemustest. Näiteks, kui tõlkemäludega kattuvuse protsent on 101%, siis hinnast arvestatakse maksumuse arvutamisel ainult 10%, kui kattuvuse protsent on 80%, siis hinnast arvestatakse maksumuse arvutamisel 20% jne. Iga kattuvuseprotsendi jaoks peab saama määrata, kui palju ühiku hinnast läheb arvesse maksumuse arvutamisel.

Süsteemi arvutatud maksumust peab saama käsitsi muuta.

[TB-TT-007](https://wiki.rik.ee/requirements/KT/TB-TT-007) Peab saama valida, kas suunata tellimus koosseisulisele tõlgile või tõlkebüroole (nimekirja haldamine kirjeldatud siin: [TB-TP-055](https://wiki.rik.ee/requirements/KT/TB-TP-055) ).

[TB-TT-009](https://wiki.rik.ee/requirements/KT/TB-TT-009) Ressursi otsingu läbiviimisel vaatab süsteem, kas koosseisuliste tõlkijate seast on keegi vaba (nt kalendris on aeg vaba) ning kas vaba tõlkija valdab vajalikku keelt. Kui majasisene ressurss puudub, otsitakse tõlkebüroode seast.

[TB-TT-010](https://wiki.rik.ee/requirements/KT/TB-TT-010) Automaatselt teostatud ressursi otsingu tulemuste nimekirjast peab olema võimalik valida sobiv tegija ja suunata temale tellimus.

[TB-TT-011](https://wiki.rik.ee/requirements/KT/TB-TT-011) Peab olema võimalik lisada tellimuse teostaja käsitsi, kui:

on konkreetselt teada, kes peab tellimuse tõlkimisega tegelema;

automaatselt teostatud ressursi otsingu tulemustes puudub sobiv teostaja.

[TB-TT-012](https://wiki.rik.ee/requirements/KT/TB-TT-012) Tellimuse suunamisel teostajale (koosseisulisele tõlgile või tõlkebüroole) peab:

Muutuma tellimuse staatus. Uueks staatuseks on "Tõkijale suunatud".

Süsteem saatma teavituse tõlkijale/tõlkebüroole, et uus tellimus on tulnud.

Ilmuma uus kanne asutuse ja kasutaja kalendrisse (suuliste tõlketellimuste puhul).

[TB-TT-013](https://wiki.rik.ee/requirements/KT/TB-TT-013) Peab olema võimalik üles laadida vähemalt järgmised failitüübid: Microsoft Word, Excel, PowerPoint, OpenOffice, Adobe, Adobe PageMaker6.5, Adobe InDesign CS, Adobe FrameMaker 7, HTML, XML, SGML, XLIFF, Interleaf/Quicksilver, StarOffice, Clipboard, helifailid (wav/mp3/ogg/amr/mp2), videofailid (AVI, MKV, MOV, MP4, RM, TS, VOB, WMV).

**I etappi peaks jääma lõppkasutajate poolt kõige populaarsemad failtüübid: ala Word, Excel jms. Täpsustame kasutajaintervjuudes.**

[TB-TT-014](https://wiki.rik.ee/requirements/KT/TB-TT-014) Süsteemis peab olema ID genereerimise võimekus (näiteks tellimuse jaoks). ID-numbri loomisel peab süsteem arvestama vähemalt järgmiste aspektidega:

Objekti tunnused: kirjalik tellimus (K), suuline tellimuse (S), transkribeerimine (T).

Tellimuse töö jaoks keelesuuna tähis (nt ETEN, ENET, ETRU jne).

Aasta ja kuu.

Tellimuse ja töö nr süsteemis.

Asutused kood või tähis.

Tellimuse ID-number näeb välja järgmine: PPA-2021-04-K-126, mis tähendab, et tegemist on 2021. aastal aprillis loodud PPA kirjaliku tellimusega, mis on 126. tellimus süsteemis. Vastava tellimuse number näeb välja järgmine: PPA-2021-04-K-126-ETEN-1, mis tähendab, et tegemist on kirjaliku tõlketööga ning tõlkida on vaja eesti keelest inglise keelde. Tegemist on tellimuse esimese tööga.

Tellimuse ID-numbri genereerimist peab saama määratud perioodi tagant nullida (nt aastavahetusega läheb numeratsioon nulli).

[TB-TT-015](https://wiki.rik.ee/requirements/KT/TB-TT-015) Tellimuse failide lisamisel peab käivituma tekstianalüüs, mille tulemusena kuvatakse järgmised andmed:

valdkond

tõlkemaht (tähemärkide ja/või sõnade arv)

sihtkeele valikuvõimalus

toimetamise vajaduse märkimise võimalus (kui tegemist on kirjaliku tõlketellimusega)   → II+ etapp

tõlkemäludega kattuvuse protsent

[TB-TT-016](https://wiki.rik.ee/requirements/KT/TB-TT-016) Tekstianalüüsi tulemused on failipõhised ehk kasutajale on kuvatud analüüsitud failide nimekiri koos analüüsi tulemustega iga faili juures.

[TB-TT-017](https://wiki.rik.ee/requirements/KT/TB-TT-017) Tellimus võib jaguneda mitmeks tööks. Tööd on [keelesuunapõhised.](https://wiki.rik.ee/display/KT/5.3.6.1.+Keelesuunad) Kui tellimuse raames on lisatud faili vaja tõlkida erinevatesse keeltesse, siis tellimus jaguneb mitmeks tööks vastavalt soovitud keelesuundadele.

[TB-TT-018](https://wiki.rik.ee/requirements/KT/TB-TT-018) Tühistatud tõlketellimust peab saama taastada. Tühistatud tõlketellimuse taastamine on võimalik 3 kuu jooksul. Peale 3 kuu möödumist tuleb sama töö tellimiseks luua uus tellimus.

[TB-TT-019](https://wiki.rik.ee/requirements/KT/TB-TT-019) Kui tellimus suunatakse täitjale, siis peab saama jaotada tööd erinevate täitjate vahel. Jaotamisel tuleb:

lisada soovitud täitjate arv (automaatselt pakutakse kaks täitjat, kuid kasutaja peab saama lisada rohkem, täitjate arv ei ole piiratud);

määrata täitjatele tõlkimiseks mõeldud lk arv.

Jaotatud tööde puhul saadetakse teavitus uuest tellimusest igale täitjale eraldi.