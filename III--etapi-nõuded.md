# 1. Võimalik üldnimekiri III etapi töödest

1. Avalikkusele mõeldud ülejäänud vaated; projektide, tõlkemälude haldamine jne (isik ise tõlgib lihtsustatud kujul edasiarendused, nn projekti loomine ise tõlkimiseks).  (poolitatud II etappis loodava funktsiooniga 'Ametinik ise tõlgib')
1. Kahe esimese etapi jooksul lisandunud liidesed
1. Kahe esimese etapi käigus lisandunud funktsionaalsus
1. Ülejäänud liideste integreerimine
1. Kvaliteedikontroll (QA funktsioonid)
1. Toimetamise funktsionaalsus
1. Tõlkemootori treeningmoodul
1. Kõnetuvastusmoodul
1. Lõppkasutajate koolitamine (sh teavituskampaaniad)
1. Anonümiseerimise teenus ja funktsionaalsused (I etapist lükatud III etappi)
1. Tehnilised arendustööd 2025 aastaks (II etapi kasutamise tagasiside baasilt parendused)
1. Täiendava(te) masintõlkemootori(te) lisamine ja sellega seotud uued funktsionaalsused (poolitatud II etapp)
1. Täiendavate terminibaaside liidestamine  (lükatud II etapist)
1. Kasutajate isiklike sõnastike loomise ja haldamise võimalus   (lükatud II etapist)
1. Süsteemihalduri UI  (lükatud II etapist)
1. Bürokrati liidestamine ja võimalused
1. Kasutajaandmed RTIPist. Õigustõlkide nimistu  (lükatud II etapist)
1. Tekstiliigi tuvastamise võimalused  (lükatud II etapist)
1. Statistika vaatamine ja eksportimine (edasiarendused)
1. Mõne muu NLTP funktsionaalsuste liidestamine (taaskasutamine):   
    1. Ilma tellimisprotsessita "ise-kohe-tõlgin-järeltoimetan"  
    1. Tradosega ühendamise plugin MTeega (NLTP https://nltp.ut.ee/about#/) 
    1. Ilma tellimisprotsessita "ise-kohe-tõlgin-järeltoimetan"  
    1. Veebilehe tõlkimise võimalus (koos käsitsi parandustega, salvestamised)  
    1. Tradosega ühendamise plugin MTeega (NLTP https://nltp.ut.ee/about#/)


# 2. III etapi nõuded eelanalüüsist

Eelanalüüsi dokument: [Keskse tõlkemooduli ärianalüüs ning prototüübi loomine](https://wiki.rik.ee/pages/viewpage.action?pageId=82480426)

**Allpool toodud nõuded on välja jäänud I ja II etapist. Analüüsida mida neist kaasata III etappi:**


## 2.1 Kasutajate ja rollide haldus

[TB-TP-089](https://wiki.rik.ee/requirements/KT/TB-TP-089) - [TP-KKH](https://wiki.rik.ee/requirements/KT/TP-KKH) Ametniku kasutajakonto peab sulguma automaatselt siis, kui ametnik on töölt lahkunud. Vastavad andmed liiguvad süsteemi RTIP-i kaudu. 



## 2.2 Teavitused

Süsteemi peavad lisanduma järgmised teavitused:

1. Avaliku kasutaja teavitused 

   1. Teavitused projektide kohta
       * Teavitame, et Teie tõlkeprojekti "Nimetus" ei ole viimase kolme kuu jooksul kasutatud. Tõlkeprojekt kustutatakse süsteemi poolt automaatselt 10 päeva pärast. Kui soovite tõlkeprojekti kasutamist jätkata, palun logige sisse .... (link).

   1. Teavitused tõlkemälude kohta
       * Teavitame, et Teie tõlkemälu "Valdkond" ei ole viimase kolme kuu jooksul kasutatud. Tõlkemälu kustutatakse süsteemi poolt automaatselt 10 päeva pärast. Kui soovite tõlkemälu kasutamist jätkata, palun logige sisse .... (link).



## 2.3 Edasised liidestused

Väline CAT tool, järgmiste masintõlkemootorite (mudelite) integreerimine; Tõlkebüroodega liidestumine; Kvaliteedikontrolli tööriist; Terminibaaside lisamine - Esterm, IATE; Sõnastikud- EuroVoc; TM andmebaas - Euramis, Tõlkemälu asemel võib olla ka eTranslation liidestus, mis ongi ELi tekstide masintõlge - eTranslation või Eur-Lex;  Outlook; Dokumendihaldussüsteemid; Riigi Teataja; SAP; Avaandmete portaal; 




## 2.4 Tellimuste loomine, korraldamine ja tõlkimine (ehk sisemise tõlkimise tööriista kasutamist)
Kõnetuvastusmoodul, toimetamise funktsionaalsus, kvaliteedikontroll 

### 2.4.1 Tõlketeenuse tellimine

[TB-TT-015](https://wiki.rik.ee/requirements/KT/TB-TT-015) Tellimuse failide lisamisel peab käivituma tekstianalüüs, mille tulemusena kuvatakse järgmised andmed:

toimetamise vajaduse märkimise võimalus (kui tegemist on kirjaliku tõlketellimusega)

valdkond


### 2.4.2 Tõlketellimuse tõlkimine


[TB-KTT-003](https://wiki.rik.ee/requirements/KT/TB-KTT-003) Tekstianalüüsi käigus peab süsteem välja selgitama, milliste valdkondade alla tekst kuulub.  

[TB-KTT-005](https://wiki.rik.ee/requirements/KT/TB-KTT-005) Peab olema võimalik automaatselt määrata tõlkemälusid tõlgitavale tekstile, lähtudes teksti sisust.

[TB-KTT-009](https://wiki.rik.ee/requirements/KT/TB-KTT-009) Peab olema võimalik kasutada süsteemiga liidestatud terminibaase.

Süsteem peab näitama termini tõlgendust erinevates terminibaasides ning kasutaja peab saama valida, millist tõlgendust ta kasutab.  

[TB-KTT-010](https://wiki.rik.ee/requirements/KT/TB-KTT-010) Peab olema võimalik käivitada automaatset kvaliteedikontrolli.

[TB-KTT-011](https://wiki.rik.ee/requirements/KT/TB-KTT-011) Automaatse kvaliteedikontrolli tulemustes peab kuvama:

leitud vigade arvu

leitud vigu koos pakutavate parandustega

[TB-KTT-012](https://wiki.rik.ee/requirements/KT/TB-KTT-012) Peab olema võimalik loobuda automaatse kvaliteedikontrolli käigus pakutud vigade parandustest või need aktsepeerida.

[TB-KTT-035](https://wiki.rik.ee/requirements/KT/TB-KTT-035) Kasutaja peab saama lisada termineid oma sõnastikku.  

[TB-KTT-037](https://wiki.rik.ee/requirements/KT/TB-KTT-037) Peab olema võimalik kasutada transkribeerimist.

[TB-KTT-039](https://wiki.rik.ee/requirements/KT/TB-KTT-039) Transkribeeritud teksti peab olema võimalik muuta.

[TB-KTT-040](https://wiki.rik.ee/requirements/KT/TB-KTT-040) Transkribeeritud tellimuse staatuseks on "Transkribeeritud".

[TB-KTT-042](https://wiki.rik.ee/requirements/KT/TB-KTT-042) Kvaliteedikontrolli tööriista abil peab saama kontrollida vähemalt järgmist:

õigekirja ja grammatikat;

topelttühikuid;

kirjavahemärke;

kogemata korratud sõnu (et teatud terminid oleksid alati tõlgitud identselt või jäetud alati tõlkimata);

et numbrid alg- ja sihttekstis oleksid alati ühesugused;

et märgendeid ei oleks puudu.

Kvaliteedikontrolli tulemina luuakse raport – tõlkija/toimetaja käib raporti üle, parandab vajaliku ja märgib ära valepositiivsed.

Kvaliteedikontrolli integreeritud spell-checker peab töötama pidevalt teksti sisestamise ajal (Selgitus: a la Wordi lahendus. Selline lähenemine ei tekita süsteemile täiendavat koormust).→ III etapp

### 2.4.3 Tellimuse tagastamine 

[TB-TTPTT-001](https://wiki.rik.ee/requirements/KT/TB-TTPTT-001) Kasutaja peab saama tõlkemälu süsteemi üles laadida.

Tõlkemälude võimalikud formaadid on [TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058)

Tavakasutaja kõikide tõlkemälude maht saab olla kokku 1GB ( [TB-AK-023](https://wiki.rik.ee/requirements/KT/TB-AK-023) ). Ühe lisatava faili maht saab olla maksimaalselt 20MB. 

Ametniku tõlkemälu maksimaalne maht ei ole piiratud.




### 2.4.4 Toimetamine

[TB-KTT-010](https://wiki.rik.ee/requirements/KT/TB-KTT-010) Peab olema võimalik käivitada automaatset kvaliteedikontrolli.

[TB-KTT-011](https://wiki.rik.ee/requirements/KT/TB-KTT-011) Automaatse kvaliteedikontrolli tulemustes peab kuvama:

leitud vigade arvu

leitud vigu koos pakutavate parandustega

[TB-KTT-012](https://wiki.rik.ee/requirements/KT/TB-KTT-012) Peab olema võimalik loobuda automaatse kvaliteedikontrolli käigus pakutud vigade parandustest või need aktsepteerida.

[TB-TTT-006](https://wiki.rik.ee/requirements/KT/TB-TTT-006) Tõlgitud teksti peab olema võimalik toimetamise raames muuta.

[TB-TTT-005](https://wiki.rik.ee/requirements/KT/TB-TTT-005) Peab saama luua toimetamise raportit, milles kuvatakse:

vigade arv kokku,

automaatse kvaliteedikontrolli käigus leitud vigade arv,

käsitsi parandatud vigade arv,

vigade valdkonnad,

toimetaja kommentaarid.

[TB-TTT-004](https://wiki.rik.ee/requirements/KT/TB-TTT-004) Automaatselt loodud raporti sisu peab olema võimalik muuta.

[TB-TTT-003](https://wiki.rik.ee/requirements/KT/TB-TTT-003) Peab olema võimalik kinnitada raporti edastamist. Edastamise korral saadetakse teavitus tõlkijale ja tõlkekorraldajale, et uus raport on tulnud.

[TB-TTT-002](https://wiki.rik.ee/requirements/KT/TB-TTT-002) Kui tõlketellimuse toimetamine on lõpetatud, peab toimuma automaatne tõlkemälude uuenduste edastamine tõlkemälu omanikule.

[TB-KTT-017](https://wiki.rik.ee/requirements/KT/TB-KTT-017) Tõlkemälude uuendamise ettepanekute edastamisel saadab süsteem teavituse tõlkemälu omanikule, et tõlkemälu uuendamise ettepanekud on tulnud.

[TB-KTT-019](https://wiki.rik.ee/requirements/KT/TB-KTT-019) Maksumuse arvutamine peab toimuma automaatselt. Maksumust arvutatakse tõlgitud/toimetatud tähemärkide arvu, keelesuuna ja lehekülgede arvu järgi. 

[TB-KTT-020](https://wiki.rik.ee/requirements/KT/TB-KTT-020) Peab olema võimalik muuta/kinnitada automaatselt arvutatud tööde maksumust.


 
### 2.4.5 [TP-TPS](https://wiki.rik.ee/requirements/KT/TP-TPS) - Tõlkimiseks kasutatavate funktsionaalsuste seadistamine (masintõlge, tõlkemälud, terminibaasid). 

[TB-TP-050](https://wiki.rik.ee/requirements/KT/TB-TP-050) Kasutajale tuleb kuvada süsteemiga liidestatud terminibaase ning kasutaja peab saama muuta terminibaaside valikut.



## 2.5 Anonümiseerimise teenus 

analüüs II etapp, arendus III etapp




## 2.6 Järgnevate masintõlkemootorite integreerimine

Lisame masintõlkemootoreid (I etapis ainult MTee), vaja täpsustada sihtkasutajatega.

II etapi tulem: Masintõlkemootori valdkonna valikuvõimalused ja masintõlke ning tõlkemälu prioriteedi valikuvõimalused

III etapi tulem: Tõlkemootori treeningmoodul



## 2.7 Tekstiliigi tuvastamise võimalused 
Teksti valdkonna tuvastamise tööriista implementeerimine



## 2.8 Sisu toimetamine 

[TP-ST](https://wiki.rik.ee/requirements/KT/TP-ST) - Üldise tõlkemälude osas tulnud muudatusettepanekute ülevaatamine, vajadusel nende korrigeerimine, andmekaitsenõuete jälgimine ning muud tegevused, mis on seotud terminite lisamisega kesksesse andmebaasi ning tõlkemälude edastamisega masintõlkemootorile.

[TB-TP-107](https://wiki.rik.ee/requirements/KT/TB-TP-107) Üldise tõlkemälu osas tulnud ettepanekud suunatakse sisutoimetajale. Sisutoimetaja peab saama üldise tõlkemälu osas tulnud muudatusettepanekuid muuta (täiendada sisu), aktsepteerida ning nendest loobuda.

Aktsepteerimise korral täiendatakse üldise tõlkemälu sisu.

[TB-TP-108](https://wiki.rik.ee/requirements/KT/TB-TP-108) Tõlgete vastuvõtmisel (kui tellija on tellimuse aktsepteerinud) saadetakse teavitus sisutoimetajale, et uus tõlge on valminud.

[TB-TP-109](https://wiki.rik.ee/requirements/KT/TB-TP-109) Sisutoimetaja peab saama:

vaadata, mis valdkonnaga on uus tõlgitud tellimus seotud;

millised masintõlkemootorid on keskkonnaga liidestatud;

suunata tõlgitud tellimus valitud masintõlkemootorile;

täiendada/muuta tõlgitud tellimuse sisu;

loobuda tõlgitud tellimuse suunamisest masintõlkemootorile, lisades põhjuse, miks on loobutud.



## 2.9 Sõnastike haldamine 

[TB-TP-122](https://wiki.rik.ee/requirements/KT/TB-TP-122) Kasutaja peab saama luua sõnastikke. Süsteemis olevaid sõnastikke peab saama:

eksportida

importida

kustutada

muuta

[TB-TP-095](https://wiki.rik.ee/requirements/KT/TB-TP-095) Tõlkemälu sisu muutmisel või sõnastike terminite asendamisel tuleb vastav tegevus logida ka objekti muudatusena ja muutjana kuvada kasutajat, kes muudatuse tegi.




## 2.10 Tagasiside andmine 
[TP-TA](https://wiki.rik.ee/requirements/KT/TP-TA) - Süsteemi töö, võimaluste ning tõlkekvaliteedi kohta tagasiside andmine.

[TB-TP-085](https://wiki.rik.ee/requirements/KT/TB-TP-085) Tagasisidet peab saama anda iga süsteemi kasutaja sõltumata sellest, kas ta on või ei ole süsteemi sisse logitud.

[TB-TP-086](https://wiki.rik.ee/requirements/KT/TB-TP-086) Tagasiside andmisel peab olema võimalik:

lisada ekraanipilt

sisestada sõnum

paluda vastust oma tagasisidele (sellisel juhul peab kasutaja sisestama oma e-postiaadressi).

Märkus: tagasiside funktsioon peab töötama nagu Google translate'i tagasiside.

[TB-TP-087](https://wiki.rik.ee/requirements/KT/TB-TP-087) Tagasiside peab liikuma infosüsteemi omanikule või omanikumääratud kasutajatele.




## 2.11 Avalikkusele mõeldud protsessid

[TB-AK-001](https://wiki.rik.ee/requirements/KT/TB-AK-001) Süsteem peab teostama tekstianalüüsi lisatud faili kohta. Tekstianalüüsi tulemusena kuvatakse kasutajale aruanne, mis sisaldab:

mahuhinnangut (tähemärkide arv, kattuvusprotsent)

teksti valdkonda

algkeelt

Tekstianalüüsi tulemusena kuvatud valdkonna ja algkeele andmeid peab saama muuta.

[TB-AK-002](https://wiki.rik.ee/requirements/KT/TB-AK-002) Sisselogitud kasutajal peab olema võimalik lisada oma tõlkemälu. Tõlkemäludel peab olema mahupiirang 1GB (kõik kasutaja tõlkemälud kokku).

[TB-AK-003](https://wiki.rik.ee/requirements/KT/TB-AK-003) Sisselogitud kasutajal peab olema võimalik alla laadida tõlkemälu.

[TB-AK-004](https://wiki.rik.ee/requirements/KT/TB-AK-004) Süsteem peab kustutama kasutaja tõlkemälu, kui seda pole kolme kuu jooksul kasutatud. Kasutajale saadetakse sellekohane teavitus e-postiaadressile ning kuvatakse ka kasutaja avalehel.

[TB-AK-005](https://wiki.rik.ee/requirements/KT/TB-AK-005) Peab olema võimalik tellida tõlke- või toimetamistöid tõlkebüroolt.

[TB-AK-006](https://wiki.rik.ee/requirements/KT/TB-AK-006) Speller peab teksti tõlkimisel ise käivituma.

[TB-AK-007](https://wiki.rik.ee/requirements/KT/TB-AK-007) Sisselogitud kasutaja peab saama kasutada kvaliteedikontrolli.

[TB-AK-008](https://wiki.rik.ee/requirements/KT/TB-AK-008) Sisselogitud kasutaja peab saama teksti toimetada (teha tõlgitud tekstis parandusi).

[TB-AK-009](https://wiki.rik.ee/requirements/KT/TB-AK-009) Esmakordselt sisselogitud kasutajalt küsitakse nõusolekut tema andmete töötlemiseks, sh kasutaja tõlkemälu kasutamiseks (Selgitus: tõlkekeskkonna omanikul peab olema võimalus kasutada avaliku kasutaja loodud tõlkemälu üldise tõlkemälu täiendamiseks).

[TB-AK-010](https://wiki.rik.ee/requirements/KT/TB-AK-010) Peab olema võimalik dokumente üles laadida ja samas formaadis saada neid tagasi.

[TB-AK-011](https://wiki.rik.ee/requirements/KT/TB-AK-011) Sisselogitud kasutajal peab olema võimalik kasutada anonümiseerimise ja/või pseudonümiseerimise teenust.

[TB-AK-012](https://wiki.rik.ee/requirements/KT/TB-AK-012) Sisselogitud kasutajal peab olema võimalik luua tõlkeprojekte.

[TB-AK-013](https://wiki.rik.ee/requirements/KT/TB-AK-013) Süsteem peab hoidma sisselogitud kasutaja loodud tõlkeprojekti kolm kuud. Kui kasutaja pole oma projektiga kolme kuu jooksul tegelenud, siis kustutatakse see projekt süsteemist ära. Kasutajale saadetakse selle kohta teavitus (eelnevalt kuvatakse süsteemis ka hoiatus, et projekti hoitakse veel X päeva ning seejärel kustutatakse).

[TB-AK-014](https://wiki.rik.ee/requirements/KT/TB-AK-014) Kasutaja peab saama:

tõlkida trükitud teksti

tõlkida tekstifaili

transkribeerida helifaili  → III etapp (Kõnetuvastusmoodul)

[TB-AK-015](https://wiki.rik.ee/requirements/KT/TB-AK-015) Kasutaja peab saama tõlkimisel määrata järgmised parameetrid:

valdkond

algkeel ja sihtkeel

[TB-AK-016](https://wiki.rik.ee/requirements/KT/TB-AK-016) Sihtkeele määramisel peab saama valida mitu keelt korraga.

[TB-AK-017](https://wiki.rik.ee/requirements/KT/TB-AK-017) Kasutaja peab saama tõlkimiseks üles laadida korraga ainult ühe faili.

Ühe üleslaetava faili maksimaalne lubatud suurus on 20MB.

Üleslaetava faili võimalikud formaadid on: Microsoft Word, Excel, PowerPoint, OpenOffice, Adobe, Adobe PageMaker6.5, Adobe InDesign CS, Adobe FrameMaker 7, HTML, XML, SGML, XLIFF, Interleaf/Quicksilver, StarOffice, Clipboard, Helifailid (wav/mp3/ogg/amr/mp2).


[TB-AK-018](https://wiki.rik.ee/requirements/KT/TB-AK-018) Avalehel peab olema kuvatud tagasiside andmise võimalus.

[TB-AK-019](https://wiki.rik.ee/requirements/KT/TB-AK-019) Sisselogitud kasutajal peab olema võimalik kasutada tõlkimiseks oma tõlkemälu ja sõnastikke.

[TB-AK-020](https://wiki.rik.ee/requirements/KT/TB-AK-020) Sisselogitud kasutajal peab olema võimalik kasutada konteksti otsingut. 

Konteksti otsingut saab käivitada nii, et valida algtekstis vastav sõnapaar või sisestada kontekstiotsingu aknasse vastav tekst. Kontekstiotsingu tulemustes kuvatakse leitud kontekstid koos valdkonnaga, mille seast saab kasutaja valida ja asendada valitud teksti või sulgeda konteksti aken. Asendamine on võimalik ainult juhul, kui algtekstis oli midagi valitud ning kasutajale kuvatakse valik “Asenda” samuti ainult juhul, kui oli algtekstist mingi osa valitud.

Peab olema võimalik kasutada ka valikut “Asenda kõik” - sellisel juhul asendatakse kõik vastavad kohad sihttekstis ning süsteem märgib ära kõik need kohad, mis ta on asendanud.

[TB-AK-021](https://wiki.rik.ee/requirements/KT/TB-AK-021) Peab olema sõnastiku loomise võimalus. Uue sõnapaari lisamiseks tuleb valida vastav sõna algtekstis ning sihttekstis ning teha valik “lisa sõnastikku”.

[TB-AK-022](https://wiki.rik.ee/requirements/KT/TB-AK-022) Uue tõlkemälu lisamisel peab olema võimalik määrata vähemalt järgmised parameetrid:

tõlkemälu valdkond;

keelesuunad;

faili nimi (peab olema võimalik täpsustada faili nime).

[TB-AK-023](https://wiki.rik.ee/requirements/KT/TB-AK-023) Ühe kasutaja loodud/lisatud tõlkemälude kogumaht saab olla maksimaalselt 1GB.

[TB-AK-024](https://wiki.rik.ee/requirements/KT/TB-AK-024) Tõlkemälu muutmisel peab olema võimalik muuta tõlkemälu üldiseid parameetreid (keelesuunad, faili nimi jne) ning tõlkemälu sisu.

[TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058) Tõlkemälusid peab saama üles laadida. Peab olema võimalik üles laadida tõlkemälusid vähemalt järgmistes formaatides:

txt

tmx

xlf

sdlxliff

sdltm

txml

ttx

tmw

[TB-TP-060](https://wiki.rik.ee/requirements/KT/TB-TP-060) Tõlketellimuse tõlkimisel peab olema võimalik luua uus tõlkemälu tõlgitud tõlketellimuse põhjal (näiteks kasutajale on kuvatud valik „loo uus tõlkemälu selle tõlketellimuse põhjal“).

[TB-TP-061](https://wiki.rik.ee/requirements/KT/TB-TP-061) Tõlketellimuse tõlkimisel täiendatakse automaatselt tõlkimiseks kasutatavat tõlkemälu.

[TB-TP-070](https://wiki.rik.ee/requirements/KT/TB-TP-070) Tõlkemälu sisu muutmisel kuvatakse kasutajale vähemalt järgmised andmed:

algkeele ja sihtkeele tekstid;

otsingu võimalus;

„Asenda kõik“ valik.

[TB-TP-078](https://wiki.rik.ee/requirements/KT/TB-TP-078) Tõlkemälusid peab olema võimalik liita. Näiteks liita üheks kõik eesti-inglise suunal olevad tõlkemälud, mis kuuluvad erinevatesse valdkondadesse.

[TB-TP-079](https://wiki.rik.ee/requirements/KT/TB-TP-079) Kasutaja peab saama liita kõik tõlkemälud, mis on temale kättesaadavad. Liitmisel:

luuakse uus tõlkemälu ning määratakse kõik esialgsed parameetrid;

vanad tõlkemälud säilivad, kuni neid pole kehtetuks tunnistatud;

tuleb teha valik, kas tõlkemälude liitmisel säilitatakse kõik erinevad tõlkevasted või ainult viimatine (st kui ühele lausele on 10 erinevat tõlkeversiooni, siis mis nendega tehakse).

[TB-TP-080](https://wiki.rik.ee/requirements/KT/TB-TP-080) Tõlkemälusid ei ole võimalik lahutada.

[TB-AK-025](https://wiki.rik.ee/requirements/KT/TB-AK-025) Sisse logitud kasutaja peab saama oma tõlkeprojekti pikendada:

Tõlkeprojekti saab maksimaalselt pikendada kolm korda.

Tõlkeprojekti pikendamisel peab süsteem kontrollima, mitu korda tõlkeprojekti on juba pikendatud. Kui kasutaja on oma tõlkeprojekti kolm korda pikendanud, siis kuvatakse kasutajale vastav teade.

[TB-AK-026](https://wiki.rik.ee/requirements/KT/TB-AK-026) Sisselogitud kasutaja peab saama kustutada:

tõlkeprojekti

tõlkemälu

Kustutatud projekt/tõlkemälu eemaldataks süsteemist kohe.

[TB-AK-027](https://wiki.rik.ee/requirements/KT/TB-AK-027) Tõlkeprojekti toimetamisel peab olema võimalik lisada toimetatavale osale kommetaare.

[TB-AK-028](https://wiki.rik.ee/requirements/KT/TB-AK-028) Toimetatud teksti ülevaatamisel peab saama:

toimetaja tehtud parandusi aktsepteerida,

toimetaja tehtud parandustest loobuda,

viia sisse oma parandusi.



## 2.12 Lõppkasutajate koolitamine (sh teavituskampaaniad) 



# 3. III etapi nõuded I etapi detailanalüüsist 

Siin peatükis on loetletud ideed/nõuded mis selgusid I etapi kasutajaintervjuude käigus, kuid mis jäid II etapi arendusplaanist välja.

## 3.1 Bürokrati liidestamine TV-sse

1. Liidestuse tegemine
    * Github: https://github.com/buerokratt

1. Abitekste kasutada Bürokrati treeningtekstidena. Kui bürokratt ei suuda kasutaja küsimusele vastata, siis suunab küsimuse kasutajatoele. Vaadata üle mis formaadis me sõnastame kasutaajliidese abitekstid. 
   * Treeningtekstid on RASA formaadis: https://rasa.com/docs/rasa/training-data-format/


## 3.2 Tellimused

1. Mitme lähtekeele lisamine tellimusele - sisendkeele põhjal jaguneks tellimus mitmeks projektiks. (esialgu jagame sihtkeele põhjal).

1. Digiallkirjastatud dokumentide eeltöötlus - digiallkirjastatud dokumendid on vaja enne tõlkimist lahti pakkida.

1. Tõlgete digiallkirjastamine - Kohtutes tuleb kõik tõlked peale valmimist digiallkirjastada. Praegu tekitab see juurde omajagu lisatööd, ideaalis võiks tõlkija teha ka digiallkirjastamise CATis. 

1. Keelata failide alla laadimine (nagu nt MemoQs, ka see võimalus peaks Tõlkevärava CATis olemas olema) ja failid liiguksid edasi tagasi turvaliselt ainult serveris. See lahendus tõstaks oluliselt turvalisust. Praegu ei omata ülevaadet, kuhu ja kelle arvutisse fail alles jääb ning mis sellega edasi tehakse. 

1. Lähtefailide formaat: Järgnevad formaadid mida kasutajad intervjuudes välja tõid, kuid MateCat ei toeta nende tõlkimist: msg, asice, zip, 7z, eml, jpg, akt, xst
   * Kaaluda lisaarendust, et tagada antud formaadis lähtefailide üleslaadimine ja tõlketööriistas tõlkimine ning tagasi alg formaati konverteerimine

## 3.3 Töövood

1. Kehvakvaliteediliste pdf dokumentide Word'i konverteerimine kui töövoo osa - pdf dokumente mida vaja Word'i konverteerida (kuna kvaliteet on halb, siis ilmselt manuaalse tööta ei ole võimalik seda lahendada). Tulevikus saaks määrata ühe kindla inimese, kes teeb tehnilist tööd.

1. Hinnapakkumiste küsimine töövoo osana- Tellija küsib hinda, Tõlkijad annavad hinna ja läheb tagasi tellijale. Kui on suuremahuliste tõlketööde tegemine, siis tahavad lisaks hinnale ka teist kriteeriumi juurde mille alusel pakkumust vastu võtta.

1. Vandetõlkidele lisavajadus - falide edasi-tagasi saatmine: “muudetud/korrigeeritud” staatused võivad vajalikud olla

## 3.3 Hinnakirjad

1. Oma hinnakirjade seadistamise võimalused teostajatele ja tõlkebüroodele

1. Hinnakirja lisamine üleslaadides -  Kas saaks teha templiit faili? Seal oleks kirjas suund, hind, ühik. Kuidas välja näeb? Tellijad/tõlkijad lepivad kokku formaadi ja seda võiks küsida riigihanke lisana, Tõlkevärav toetaks selle üles laadimist. Mitu asutust ja Tõlkefirmad lepiksid omavahel kokku. Parima tava dokument luua? 

## 3.4 Liidestused

1. RTIP liidestus, et teha kooskõlastamist töövoo osana - Rahandusministeerium kooskõlastab RTIPis, hinnapakkumised lähevad sinna ja seal vaadatakse üle (ülevaatajateks on üldiselt tellija rollis oleva ametniku juht ja finantsjuht).






