# Tõlketeenuse tellimine:

[TB-TT-001](https://wiki.rik.ee/requirements/KT/TB-TT-001) Tellimuse esitamiseks tuleb täita tellimuse vorm. Vormil peavad olema järgmised andmeväljad: vt [2021-04-07 Ideatsioon N4 - Keskne tõlkekeskkond - RIK Avalik Conflu](https://wiki.rik.ee/display/KT/2021-04-07+Ideatsioon+N4) ptk 1.4.4. Tõlketeenuse tellimine p.2.

[Figma link](https://www.figma.com/proto/J7c9Y6btREWWmULSNqxVuX/RIK-%2F-Webapp-v2?page-id=31%3A0&node-id=1331%3A7680&viewport=-299%2C1101%2C0.11313752084970474&scaling=scale-down)

[TB-TT-003](https://wiki.rik.ee/requirements/KT/TB-TT-003) Peab olema võimalik seadistada tõlketeenuse tellimise töövoogu (kirjeldatud TO-BE tugiprotsessi [TP-TS](https://wiki.rik.ee/requirements/KT/TP-TS) nõuetes alates [TB-TP-024](https://wiki.rik.ee/requirements/KT/TB-TP-024) kuni [TB-TP-033](https://wiki.rik.ee/requirements/KT/TB-TP-033) ):

osalejate lisamine/eemaldamine (osaleb ainult tellija või tellija ja tõlkekorraldaja);

sammude lisamine/eemaldamine (näiteks kõik tellimused saadetakse tõlkebüroole ja majasisese tegevuse sammud ei ole vajalikud).

Vt punkt 4 “Töövoogude seadistamine“→ vaja täpsustada mida täpselt silmas peeti, ilmselt II etapp. **Esimeses etapis me ei lase kasutajal kasutajaliidese kaudu töövoogusid muuta. Eelseadistatud töövood luuakse admin vaates ja kasutaja saab nende vahel valida.**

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

# Tõlketellimuse tõlkimine


[TB-KTT-001](https://wiki.rik.ee/requirements/KT/TB-KTT-001) Tõlkija peab saama tõlketellimust aktsepteerida. Aktsepteerimise korral:

määrab süsteem tellimuse staatuseks "Tõlkimisel";

tellijale ja tõlkekorraldajale saadab süsteem teavituse, et tellimus on tõlkimisel.

[TB-KTT-002](https://wiki.rik.ee/requirements/KT/TB-KTT-002) Peab olema võimalik käivitada automaatset tekstianalüüsi.

[TB-KTT-004](https://wiki.rik.ee/requirements/KT/TB-KTT-004) Tekstianalüüsi käigus peab süsteem tuvastama, kui palju tõlkemälu konkreetse dokumendi tõlkimisel aidata saab (st kui palju on korduvaid ning kui palju mälus leiduvaid sarnaseid segmente). Süsteem peab näitama kokkulangevuse protsenti.

[TB-KTT-006](https://wiki.rik.ee/requirements/KT/TB-KTT-006) Tekstianalüüsi tulemustes peab kuvama eelnevalt määratud seadistusi:

keelesuunad (määratud tõlketaotluses)

tõlkemälude ja masintõlke kasutamise prioriteedid (määratud kasutaja seadistustes)

terminibaasid (määratud kasutaja seadistustes)

**I etapp pigem kasutaja valib (iga töö korral) loetelust need väärtused, mitte tema seadistustest**

[TB-KTT-007](https://wiki.rik.ee/requirements/KT/TB-KTT-007) Tõlketellimuse tõlkimiseks peab olema võimalik kasutada tõlkemälusid ja masintõlget.

[TB-KTT-008](https://wiki.rik.ee/requirements/KT/TB-KTT-008) Süsteem peab teksti tõlkima segmentide kaupa. Teksti jagamine segmentideks peab toimuma automaatselt (kasutaja sekkumiseta).

[TB-KTT-009](https://wiki.rik.ee/requirements/KT/TB-KTT-009) Peab olema võimalik kasutada süsteemiga liidestatud terminibaase. I etapis liidestus Ekilexiga

[TB-KTT-013](https://wiki.rik.ee/requirements/KT/TB-KTT-013) Tõlkija peab saama suunata tõlketellimust toimetajale. Suunamisel:

määrab süsteem tellimuse staatuseks “Toimetajale edastatud”

saadab süsteem teavituse toimetajale, et uus tellimus on tulnud.

**(suunata saab, aga toimetaja ei saa süsteemis toimetada)**

[TB-KTT-018](https://wiki.rik.ee/requirements/KT/TB-KTT-018) Peab olema võimalik lisada tööde maksumust.

[TB-KTT-019](https://wiki.rik.ee/requirements/KT/TB-KTT-019) Maksumuse arvutamine peab toimuma automaatselt. Maksumust arvutatakse lähtudes tõlgitud/toimetatud tähemärkide või sõnade arvust, keelesuunast ja lehekülgede/minutite arvust. Maksumuse arvutamisel peab saama määrata, milliste parameetrite alusel arvutamine toimub.

[TB-KTT-020](https://wiki.rik.ee/requirements/KT/TB-KTT-020) Peab olema võimalik muuta/kinnitada automaatselt arvutatud tööde maksumust, tõlgitud tähemärkide, lehekülgede või minutite arvu.

[TB-KTT-021](https://wiki.rik.ee/requirements/KT/TB-KTT-021) Peab olema võimalik kinnitada, et tõlketööd on lõpetatud. Lõpetamise korral:

süsteem kontrollib, kas tellimus on toimetajale edastatud või mitte. Kui tellimus on toimetajale edastatud, siis jääb tellimuse staatuseks "Toimetajale edastatud". Kui tellimus ei ole toimetajale edastatud, siis määratakse tellimuse staatuseks "Tõlgitud".

[TB-KTT-022](https://wiki.rik.ee/requirements/KT/TB-KTT-022) Peab olema võimalik valida, kas tõlkimine toimub keskses või välises süsteemis.

[TB-KTT-023](https://wiki.rik.ee/requirements/KT/TB-KTT-023) Kui tõlkimiseks on valitud väline süsteem, peab olema võimalik valida, kas tõlkemälude eksport on vajalik. Kui on vajalik, siis:

toimub tekstianalüüs ning tõlkemälude automaatne määramine lähtudes teksti sisust.

[TB-KTT-024](https://wiki.rik.ee/requirements/KT/TB-KTT-024) Peab olema võimalik lisada/eemaldada automaatselt määratud tõlkemälusid.

[TB-KTT-025](https://wiki.rik.ee/requirements/KT/TB-KTT-025) Peab olema võimalik tõlketellimust eksportida:

kui välise süsteemiga on olemas liidestus, siis toimub tõlketellimuse ja tõlkemälude automaatne edastamine, (II +etapp)

kui välise süsteemiga puudub liidestus, siis toimub tõlketellimuse faili ja tõlkemälude allalaadimine.

[TB-KTT-026](https://wiki.rik.ee/requirements/KT/TB-KTT-026) Süsteem peab teksti tõlkimisel esitama uue segmendi alustamisel võimalikult ligilähedase tõlkevaste tõlkemälust ning tõlkija peab saama seda kasutada ja vastavalt vajadusele muuta.

[TB-KTT-027](https://wiki.rik.ee/requirements/KT/TB-KTT-027) Kui vastet tõlkemälust ei leita, peab tõlkija saama trükkida sihtteksti või kasutada masintõlget.

[TB-KTT-028](https://wiki.rik.ee/requirements/KT/TB-KTT-028) Süsteem salvestab tõlkija sisestatud sihtteksti tõlkemälu uuendamise ettepanekuna.

[TB-KTT-029](https://wiki.rik.ee/requirements/KT/TB-KTT-029) Peab olema võimalik joondada kokku algteksti ja sihtteksti segmentide kaupa (lähteteksti ja sihtteksti laused joondatakse paralleelseteks ühtseteks segmentideks ning transporditakse seejärel tõlkemälusse).

[TB-KTT-030](https://wiki.rik.ee/requirements/KT/TB-KTT-030) Peab olema võimalik jagada dokumente, nagu html, xlm jms, tag'ideks ning neid seejärel tõlkida. **?? ebaselege nõue ja vajab täpsustust**

[TB-KTT-031](https://wiki.rik.ee/requirements/KT/TB-KTT-031) Peab olema võimalik säilitada teksti vormistust.

[TB-KTT-032](https://wiki.rik.ee/requirements/KT/TB-KTT-032) Süsteem peab kuvama kõiki tõlkemäludest leitud ja masintõlke pakutud vasteid.

[TB-KTT-033](https://wiki.rik.ee/requirements/KT/TB-KTT-033) Peab olema võimalik otsustada, kas pakutud segmenti olemasoleval kujul kasutada, muuta või see tagasi lükata.

[TB-KTT-034](https://wiki.rik.ee/requirements/KT/TB-KTT-034) Peab olema võimalik eraldi kinnitada iga segmendi tõlget.

[TB-KTT-036](https://wiki.rik.ee/requirements/KT/TB-KTT-036) Peab olema võimalik uues tekstis esinevad terminid automaatselt terminibaasis leiduvate sihtkeelsete vastetega asendada.

[TB-KTT-038](https://wiki.rik.ee/requirements/KT/TB-KTT-038) Tõlkija peab saama tõlketellimusest loobuda. Loobumise korral:

määrab süsteem tellimuse staatuseks "Loobutud";

saadab süsteem tõlkekorraldajale teavituse, et tõlkija on tellimusest loobunud.

[TB-KTT-041](https://wiki.rik.ee/requirements/KT/TB-KTT-041) Tekstianalüüs toimub ainult kasutajaga jagatud tõlkemälude seas.

# Toimetamine - I etapis toimub toimetamine välises süsteemis

_1. Toimetada võib/saab välises süsteemis, nt kui kasutaja (tõlkija/tõlkebüroo/tõlkekorraldaja) laadib alla tõlgitud XLIFF faili ja toimetab seda välises tõlkeprogrammis ja siis laadib tellimuse juurde selle XLIFFi üles tagasi, st siis on ka Tõlkeväravas tõlkimise etapis toimetatud versioon (aga viide toimetamisele kui sammule puudub)._

_2. Toimetada võib/saab Tõlkeväravas tõlke etapis, nt kui kasutaja (tõlkija ise enda tööle/tõlkebüroo ise enda tööle/tõlkekorraldaja, enda tellitud tellimuses) avab juba tõlgitud versiooni TV-s ja teeb endale sobivad muudatused tõlke etapis olevas failis ja salvestab sellega üle varasema tõlke._

[TB-TTT-001](https://wiki.rik.ee/requirements/KT/TB-TTT-001) Peab olema võimalik kinnitada, et toimetamine on lõpetatud. Lõpetamise korral määrab süsteem tõlketellimuse staatuseks "Toimetatud".

[TB-TTT-007](https://wiki.rik.ee/requirements/KT/TB-TTT-007) Toimetaja peab saama tõlketellimust aktsepteerida. Aktsepteerimise korral:

määrab süsteem tellimuse staatuseks "Toimetamisel";

süsteem saadab tellijale ja tõlkekorraldajale teavituse, et tellimus on toimetamisel.

[TB-TTT-006](https://wiki.rik.ee/requirements/KT/TB-TTT-006) Tõlgitud teksti peab olema võimalik toimetamise raames muuta. 

**I etapp peab olema võimalik alla laadida tõlgitud XLIFF faili **

[TB-KTT-018](https://wiki.rik.ee/requirements/KT/TB-KTT-018) Peab olema võimalik lisada tööde maksumust.

# Tellimuste tagastamine

[TB-TTPTT-001](https://wiki.rik.ee/requirements/KT/TB-TTPTT-001) Kasutaja peab saama tõlkemälu süsteemi üles laadida.  

Tõlkemälude võimalikud formaadid on  [TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058)

Tavakasutaja kõikide tõlkemälude maht saab olla kokku 1GB ( [TB-AK-023](https://wiki.rik.ee/requirements/KT/TB-AK-023) ). Ühe lisatava faili maht saab olla maksimaalselt 20MB.

Ametniku tõlkemälu maksimaalne maht ei ole piiratud.

[TB-KTT-024](https://wiki.rik.ee/requirements/KT/TB-KTT-024) Süsteem peab kasutajale automaatselt kuvama määratud tõlkemälude nimekirja. Kasutajal peab olema võimalik lisada/eemaldada automaatselt määratud tõlkemälusid.

(Selgitus: Süsteemis on asutustel oma nimekiri tõlkemäludest, lisaks üldine tõlkemälu. Kasutaja vaatab automaatselt määratud tõlkemälud üle ning otsustab, kas pakutud valdkonnad sobivad või mitte.)

[TB-KTT-014](https://wiki.rik.ee/requirements/KT/TB-KTT-014) Tõlkemälude uuendamise ettepanekuid peab olema võimalik edastada tõlkemälude omanikele. II etapp?

[TB-TTPTT-002](https://wiki.rik.ee/requirements/KT/TB-TTPTT-002) Peab olema võimalik märkida tõlketellimust lõpetatuks. Lõpetamise korral:

määrab süsteem tellimuse staatuseks "Lõpetatud",

tellijale saadab süsteem teavituse, et tellimus on lõpetatud.

# Lõpetatud tellimuse vastuvõtmine


[TB-TTV-001](https://wiki.rik.ee/requirements/KT/TB-TTV-001) Tellija peab saama tõlgitud/toimetatud või parandatud tõlketellimust aktsepteerida. 

[TB-TTV-002](https://wiki.rik.ee/requirements/KT/TB-TTV-002) Tõlketellimuse aktsepteerimise korral saadetakse tõlkekorraldajale ja sisutoimetajale teavitus, et tellija on aktsepteerinud tõlgitud/toimetatud/parandatud tellimuse.

[TB-TTV-003](https://wiki.rik.ee/requirements/KT/TB-TTV-003) Tõlketellimuse aktsepteerimise korral luuakse koondraport, mis sisaldab järgmisi andmeid:

tõlke- ja toimetamistööde maksumus

tööde teostamisele kulunud aeg

tõlgitud tähemärkide arv

tõlkija andmed

toimetaja andmed

keelesuunad

kasutatud tõlkemälude valdkonnad

kommentaarid

[TB-TTV-005](https://wiki.rik.ee/requirements/KT/TB-TTV-005) Tõlkekorraldaja peab saama tõlgitud/toimetatud/parandatud tõlketellimuse kinnitada.

[TB-TTV-006](https://wiki.rik.ee/requirements/KT/TB-TTV-006) Tõlgitud/toimetatud/parandatud tõlketellimuse kinnitamisel muudetakse tõlketellimuse staatust. Uueks staatuseks on "Vastuvõetud".

[TB-TTV-007](https://wiki.rik.ee/requirements/KT/TB-TTV-007) Tellija peab saama tõlgitud/toimetatud või parandatud tõlketellimusele tellida parandustöid.

[TB-TTV-008](https://wiki.rik.ee/requirements/KT/TB-TTV-008) Parandustööde tellimisel peab saama kirjeldada muudatusvajadusi.

[TB-TTV-009](https://wiki.rik.ee/requirements/KT/TB-TTV-009) Parandustööde edastamisel peab süsteem tuvastama, kas tegemist on majasisese või tõlkebüroo (majavälise) tellimusega.

[TB-TTV-010](https://wiki.rik.ee/requirements/KT/TB-TTV-010) Süsteem peab majasisese tõlketellimuse parandustööde tellimused edastama koosseisulisele tõlkijale.

[TB-TTV-011](https://wiki.rik.ee/requirements/KT/TB-TTV-011) Süsteem peab majasisese tõlketellimuse parandustööde tellimuse edastamisel saatma tõlkijale teavituse, et uus parandustööde tellimus on tulnud.

[TB-TTV-012](https://wiki.rik.ee/requirements/KT/TB-TTV-012) Tõlgitud/toimetatud tõlketellimust peab saama muuta (teha parandusi).

[TB-TTV-013](https://wiki.rik.ee/requirements/KT/TB-TTV-013) Parandatud tõlketellimust peab saama tellijale tagastada.

[TB-TTV-014](https://wiki.rik.ee/requirements/KT/TB-TTV-014) Parandatud majasisese tõlketellimuse tagastamisel saadetakse tellijale teavitus, et tellimus on parandatud.

[TB-TTV-015](https://wiki.rik.ee/requirements/KT/TB-TTV-015) Parandatud tõlketellimuse tagastamisel peab muutuma tõlketellimuse staatus. Uueks staatuseks on "Parandatud".

[TB-TTV-016](https://wiki.rik.ee/requirements/KT/TB-TTV-016) Süsteem peab majavälise tõlketellimuse parandustööde tellimused edastama tõlkekorraldajale.

[TB-TTV-017](https://wiki.rik.ee/requirements/KT/TB-TTV-017) Süsteem peab majavälise tõlketellimuse parandustööde tellimuse edastamisel saatma tõlkekorraldajale teavituse, et uus parandustööde tellimus on tulnud.

[TB-TTV-018](https://wiki.rik.ee/requirements/KT/TB-TTV-018) Parandustööde tellimust (tõlgitud/toimetatud tõlketellimus koos parandussoovide kirjeldusega) peab olema võimalik edastada tõlkebüroole.

Edastamine peab olema võimalik kahel viisil:

liidestuse olemasolu korral otse liidestatud süsteemi, → II etapp 

liidestuse puudumise korral faili alla laadides.

[TB-TTV-019](https://wiki.rik.ee/requirements/KT/TB-TTV-019) Parandatud majavälise tõlketellimuse tagastamisel saadetakse tellijale ja tõlkekorraldajale teavitus, et tellimus on parandatud.

# [Keelesuunad: ](https://wiki.rik.ee/display/KT/5.3.6.1.+Keelesuunad)

Eesti-inglise-eesti

Eesti-vene-eesti

Eesti-soome-eesti

Eesti-saksa-eesti

Eesti-prantsuse-eesti

# [TP-RS](https://wiki.rik.ee/requirements/KT/TP-RS) - Ressursside haldamine
**Koosseisuliste tõlkijate ja tõlkebüroode nimekirja loomine, täiendamine ja kehtetuks muutmine.**

[TB-TP-047](https://wiki.rik.ee/requirements/KT/TB-TP-047) Tõlkebüroode ja koosseisuliste tõlkijate nimekirja saab lisada/muuta peakasutaja ja süsteemihaldur.

**I etapis võiks olla nii, et tellija (peakasutaja)  loob tõlkijale konto ja kutsub rakendusse**

[TB-TP-048](https://wiki.rik.ee/requirements/KT/TB-TP-048) Peab olema võimalik sisestada tõlketööde/toimetamistööde maksumuse arvutamise reegleid. Hinna kriteeriumiteks on vähemalt järgmised aspektid:

tähemärkide arv/minutite arv;

sõnade arv;

ühe lehekülje/minuti maksumus

keelesuund.

1 tõlkelehekülg = 1800 tähemärki koos tühikutega.

Maksumuse arvutamisel peab saama valida, milliste parameetrite alusel toimub arvutamine (sõnade arv, minutid, tähemärkide arv vms).

Maksumuse arvutamisel peab saama määrata mitu protsenti hinnast läheb arvesse sõltuvalt tekstianalüüsi tulemustest. Näiteks, kui tõlkemäludega kattuvuse protsent on 101%, siis hinnast arvestatakse maksumuse arvutamisel ainult 10%, kui kattuvuse protsent on 80%, siis hinnast arvestatakse maksumuse arvutamisel 20% jne. Iga kattuvuseprotsendi jaoks peab saama määrata, kui palju ühiku hinnast läheb arvesse maksumuse arvutamisel.

Süsteemi arvutatud maksumust peab saama käsitsi muuta.

[TB-TP-054](https://wiki.rik.ee/requirements/KT/TB-TP-054) Peab olema võimalik luua koosseisuliste tõlkijate ja tõlkebüroode nimekirja.

[TB-TP-055](https://wiki.rik.ee/requirements/KT/TB-TP-055) Koosseisuliste tõlkijate ja tõlkebüroode nimekirja loomine peab olema võimalik iga asutuse jaoks ja kogu valitsemisala jaoks eraldi.

[TB-TP-056](https://wiki.rik.ee/requirements/KT/TB-TP-056) Koosseisuliste tõlkijate ja tõlkebüroode nimekirja loomisel peab olema võimalik sisestada vähemalt järgmised andmed:

nimi

keelesuunad

tööde hinnakiri (hinnakirja raames peab saama seadistada, millisele kattuvusprotsendile kehtib mingi hind)

oskused (suuline + kirjalik, ainult suuline, ainult kirjalik)

[TB-TP-104](https://wiki.rik.ee/requirements/KT/TB-TP-104) Peab olema võimalik seadistada tõlkemahu kuvamise reegleid. Tõlkemahtu peab saama arvutada vähemalt järgmiste parameetrite alusel:

tähemärkide arv

sõnade arv

# [TP-TPS](https://wiki.rik.ee/requirements/KT/TP-TPS) - Tõlkimiseks kasutatavate funktsionaalsuste seadistamine (masintõlge, tõlkemälud, terminibaasid)


[TB-TP-049](https://wiki.rik.ee/requirements/KT/TB-TP-049) Masintõlkemootorit peab saama sisse/välja lülitada.

[TB-TP-050](https://wiki.rik.ee/requirements/KT/TB-TP-050) Kasutajale tuleb kuvada süsteemiga liidestatud terminibaase ning kasutaja peab saama muuta terminibaaside valikut.

**I etapis on ainult Ekilex**


# [TP-AIHV](https://wiki.rik.ee/requirements/KT/TP-AIHV) - Töö jaoks vajalike abitekstide, juhendmaterjalide, korduma kippuvate küsimuste haldus.

[TB-TP-057](https://wiki.rik.ee/requirements/KT/TB-TP-057) Igale vormile või andmeväljale peab olema võimalik lisada abiteksti.

[TB-TP-105](https://wiki.rik.ee/requirements/KT/TB-TP-105) Abitekstide lisamine peab olema võimalik kõikidele süsteemis olevatele vormidele, nende plokkidele ja andmeväljadele ja nuppudele.

Mõned näited:

Abitekst kogu vormile: Vorm "Töölaud" - "Töölaua personaliseerimiseks kasutage valikut "Seadista". Töölaualt on võimalik eemaldada ja lisada erinevaid osasid vastavalt kasutaja soovile".

Abitekst vormi plokile: Plokk "Taustainfo failid" - "Taustainfo failide alla saate lisada tellimusega seotud faile, näiteks tõlkemälud, stiilijuhised, muud teemat puudutavad failid, mis saavad olla tõlkijale abiks."

Abitekst nupule: Nupp "Jaota" - "Jaotamise abil saate jaotada valitud tõlketööd erinevate tõlkijate vahel. Tõlketöö jaotamiseks vajutage "Jaota" ning täiendava täitja lisamiseks vajutage "Lisa veel".
