# 1. II etapi sisend

II etappi on planeeritud järgnevad teemad

1. Tehnilised arendustööd 2024 aastaks (I etapi kasutamise tagasiside baasilt parendused)
1. Kasutajate ja rollide haldus (edasiarendused: liidetused ja alternatiivsed sisselogimisviisid, B2B lahendus välistele tõlkebüroodele)
1. Tellimuste loomine, korraldamine, tõlkimine (edasiarendused)
1. Töövoogude seadistamise täiendavad võimalused (haldus kasutajaliidese kaudu)
1. Statistika vaatamine ja eksportimine (Sh piiratud üld-otsing)
1. Kalendri edasiarendus (Tellimuste kalender). Suulised tõlgid, broneerimine
1. Tõlketööriista lisafunktsionaalsused (edasiarendused)
1. Tõlkemälu haldamise funktsionaalsuse loomine
1. Teavituste haldus kasutajaliidese kaudu
1. Avaandmete defineerimine ja eksportimise võimalused s.h anonüümimise võimalused mis arendadakse III etapis (analüüs II etapp)
1. Avaliku sektori veebilehtede automaattõlge (uurida võimalusi koostööks NLTPga)
1. Teise masintõlkemootori integreerimine
1. "Ametnik ise tõlgib" funktsionaalsus
1. Eesti keele grammatika kontrollija integratisoon tõlketööriistaga (EKT projektist)

## 1.1 Tehnilised arendustööd 2024 aastaks (I etapi kasutamise tagasiside baasilt parendused)

Tööd saab kokku leppida II etapi alguses. Järgnevalt on välja toodud mõningad arendused mis võiksid antud teema alla kategoriseeruda:

1. Avalehe seadistamine
    * Kasutajad saavad valida millist infot nad avalehel näha soovivad

1. Tellimuste vaate (tulpade) seadistamine
    * Kasutajad saavad valida millist tellimuste infot nad tellimuste /alamtellimuste vaates näha soovivad

1. Süsteemihalduri kasutajaliides. Võimalikud funktsionaalused millele läbi kasutajaliidese ligipääs luuakse:  
    * klassifikaatorite haldus 
    * süsteemiüleste töövoogude haldus
    * asutuste kontode loomine
    * muud süsteemiülesed seaded

1. Abitekstide kasutajaliideses haldamine
    * Abitekste on võimalik lisada, muuta ja kustutada kasutajaliidese kaudu

1. Teostajate hinnakirja valuutade lisamine
    * Teostajatae andmebaasi hinnakirjades on võimalik valida rahaühikuks ka teisi valuutasid peale Euro

1. Auditlogide konfigureerimine
    * Ausutus saab ise konfigureerida kas teatud auditlogid salvestatakse või mitte


## 1.2 Kasutajate ja rollide haldus (edasi arendus: liidetused ja alternatiivsed sisselogimisviisid, B2B lahendus välistele tõlkebüroodele)

1. B2B lahendus - süsteem peab võimaldama büroo tõlkekorraldajal tellimusi oma tõlkidele edasi suunata

   1. Tõlkebürool on oma institutsioon. Tõlkebüroo institutsioon peab nägema teise institutsiooni (asutuse) projekte ja peab saama neid muuta ja asutuse institutsioonile need tagasi saata.
   1. Parandustööde edastamisel peab süsteem tuvastama, kas tegemist on majasisese või tõlkebüroo (majavälise) tellimusega 
   1. Parandustööde tellimust (tõlgitud/toimetatud tõlketellimus koos parandussoovide kirjeldusega) peab olema võimalik edastada tõlkebüroole
   1. Parandatud majavälise tõlketellimuse tagastamisel saadetakse tellijale ja tõlkekorraldajale teavitus, et tellimus on parandatud.

1. Võimaldada sama isikukoodiga kasutajale mitme konto loomine ühes asutuses
    * Analüüsida antud nõuet B2B lahenduse kontekstis

1. Sisselogimisviiside edasiarendus
    * Analüüsida võimalusi ligipääsu tagamiseks Eesti isikukoodi mitte omavatele inimestele (nt välismaalased) ja alternatiivsete sisselogimiseviiside (nt Google, Outlook vms) kasutamist

1. Tõlkevärava sessiooni pikkuse konfigureerimine 
    * Võimaldada sessiooni pikkust asutuse põhiselt seadistada



## 1.3 Tellimuste loomine, korraldamine, tõlkimine (edasiarendused)

1. Liidestus välise tõlketööriistaga ja tellimuste edastamine 
   * Peab olema võimalik tõlketellimust eksportida: kui välise süsteemiga on olemas liidestus, siis toimub tõlketellimuse ja tõlkemälude automaatne edastamine
   * Arutada kui oluline see on ja millises etapis vajalik!

1. Tellimuse failide lisamisel peab käivituma tekstianalüüs
   * Analüüsi tulemusena kuvatakse failide maht

1. Tõlketellimuse aktsepteerimise korral luuakse koondraport, mis sisaldab järgmisi andmeid:
   1. tõlke- ja toimetamistööde maksumus
   1. tööde teostamisele kulunud aeg
   1. tõlgitud tähemärkide arv
   1. tõlkija andmed
   1. toimetaja andmed
   1. keelesuunad
   1. kasutatud tõlkemälude valdkonnad
   1. kommentaarid

1. Tõlkekorraldaja peab saama lisada koondraportisse kommentaare.

1. Peab olema võimalik tühistatud tellimust taastada

1. Süsteem peab automaatselt otsima majasisest ressurssi ja tõlkebüroosid 
   * kasutajale kohaldatud töövoogudes on salvestatud milliseid kasutajad külge määratakse, 
       * valitud kasutajatele päringu saatmise ajastamine
       * on seotud teemaga "Töövoogude seadistamise täiendavad võimalused" (p 1.4)

1. Eelseadistatud töövoogudes toimub automaatne tõlkemälude määramine 
   * Võimalus panna templiit töövoogudele teatud tõlkemälud külge või määrata mälud eelfiltreerimisega
   * On seotud teemaga "Töövoogude seadistamise täiendavad võimalused" (p 1.4)

1. Tellimuse tagastamisel peab kasutaja saama tõlkemälu süsteemi üles laadida 
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Süsteem peab automaatselt otsima majasisest ressurssi ja tõlkebüroosid. 
   1. Otsing toimub süsteemis registreeritud koosseisuliste tõlkijate ja tõlkebüroode seast.
   1. Otsingu tulemuseks on nimekiri sobivatest koosseisulistest tõlkijatest/tõlkebüroodest või teavitus ressursi puudumise kohta.

1. Tekstianalüüsi tulemustes peab kuvama eelnevalt määratud seadistusi (kasutaja seadistustes):
   1. tõlkemälude ja masintõlke kasutamise prioriteedid 
   1. terminibaasid

1. Peab olema võimalik vahetada tõlkemälude ja masintõlke kasutamise prioriteete.

1. Peab olema võimalik edastada tõlkemälude uuendamise ettepanekud tõlkemälude omanikele.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekuid peab saama muuta.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekute edastamisel peab saama valida, kas ettepanekud saadetakse ainult tõlkemälu omanikule või uuendatakse ka kasutaja tõlkemälu.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekute edastamisel saadab süsteem teavituse tõlkemälu omanikule, et tõlkemälu uuendamise ettepanekud on tulnud.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Parandustööde tellimise edasiarendused (seotud B2B lahendusega teemas "Kasutajate ja rollide haldus" (p 1.2)):
   1. Parandustööde edastamisel peab süsteem tuvastama, kas tegemist on majasisese või tõlkebüroo (majavälise) tellimusega. 
   1. Süsteem peab majasisese tõlketellimuse parandustööde tellimused edastama koosseisulisele tõlkijale.
   1. Süsteem peab majasisese tõlketellimuse parandustööde tellimuse edastamisel saatma tõlkijale teavituse, et uus parandustööde tellimus on tulnud.
   1. Parandustööde tellimust (tõlgitud/toimetatud tõlketellimus koos parandussoovide kirjeldusega) peab olema võimalik edastada tõlkebüroole. Edastamine peab olema võimalik kahel viisil:
       1. liidestuse olemasolu korral otse liidestatud süsteemi
       1. liidestuse puudumise korral faili alla laadides.
   1. Parandatud majavälise tõlketellimuse tagastamisel saadetakse tellijale ja tõlkekorraldajale teavitus, et tellimus on parandatud.



## 1.4 Töövoogude seadistamise täiendavad võimalused (haldus kasutajaliidese kaudu)

1. Peab olema võimalik seadistada tõlketeenuse tellimise töövoogu:
   1. osalejate lisamine/eemaldamine (osaleb ainult tellija või tellija ja tõlkekorraldaja);
   1. sammude lisamine/eemaldamine (näiteks kõik tellimused saadetakse tõlkebüroole ja majasisese tegevuse sammud ei ole vajalikud)

1. Eelseadistatud tõlketeenuse töövoogu peab saama muuta 
   1. Peab saama lisada/muuta/eemaldada tegevusi, lisada/muuta/eemaldada rolle.
   1. Kõik asutused (sh B2B lahendusega loodavad tõlkebüroode institutsioonid) saavad ise seadistada enda töövooge

1. Kasutajal (Tõlkekorraldajal) peab olema võimalik salvestada töövoog isikliku eeldefineeritud tõlketeenuse töövoona ja kasutada seda tulevikus kõikide oma tellimuste jaoks

1. Luua kolm faasi ülesannete vastuvõtmisele, et kasutaja saaks aksepteerida ülesannet ka enne kui töövoog on kasutajani jõudnud:
   1. Teostajale saadetud (requested)  - teavitus(ed) saadetud
   1. Vastu võetud (accepted) - ülesanne on broneeritud teostajale kes antud töö vastu võttis ning on eemaldatud teiste kasutajate ootel ülesannete nimekirjast
   1. Teostamisel (started) - ülesanne on töös

1. Töövoos ülesande eelmisesse sammu tagasi saatmise võimaluste edasi arendus
   * Kui tellijale teatud alamtellimuse töö ei sobi, siis parandustööde tellimisel peab saama alamtellimuste töövooge avada 


## 1.5 Statistika vaatamine ja eksportimine (sh piiratud üld-otsing)

1. Peab olema võimalik teha kiirotsingut üle kogu infosüsteemi märksõna, isikute ja tõlketellimuse numbri põhjal.
   * Analüüsida asutuste ülese otsingu vajadust ning vajadusel viia see III etappi

1.  Otsingu tegemisel peab saama määrata:
   1. otsitakse ainult kasutajaga seotud asjadest;
   1. otsitakse valitud asutusega seotud asjadest;
   1. otsitakse üle kogu infosüsteemi.

1. Peab olema võimalik näha statistikat tõlketellimuste lõikes ja mis oli nende tulemus (tõlgitud, toimetatud, parandatud jne). 

1. Peab olema võimalik otsingute tulemusi eksportida.  

1. Tõlkeabitööriistas peab saama otsida tõlgitavas, tõlgitud, toimetamata ja toimetatud tekstis, kommentaarides, avalikus ja isiklikus tõlkemälus, liidestatud sõnastikes (terminibaasidest ja isiklikust sõnastikust). Peab saama otsida konteksti.

Peab olema võimalik otsida kõikidest varasemalt tõlgitud tekstidest.

1. Peab olema võimalik tehtud otsinguid salvestada. 

1. Peab olema võimalik otsingute tulemusi jagada teiste kasutajatega.

1. Peab olema võimalik teha hägusat ehk fuzzy search-otsingut.
Näide: tekstiväljadel võib olla sama isiku nimi mitut moodi kirjutatud või tekstis võivad sõna lõpud olla erinevad, kuid päringu tulemustes oleks soov selliseid ridu koos näha.

1. Kiirotsingut ja detailotsingut peab saama teha kõikide objektide kohta, mis selguvad detailanalüüsi raames, kuid arvestada tuleb vähemalt järgmiste objektidega:
   1. tõlkemälud
   1. tellimused
   1. sõnastikud
   1. terminibaasid
   1. tõlkijad/toimetajad
   1. hinnakirjad

1. Detailotsingu parameetrites peab saama määrata vähemalt järgmist:
   1. valdkond
   1. ajavahemik
   1. keelesuunad (lähtekeel ja sihtkeel eraldi)
   1. seotud kasutaja andmed (tõlkija, toimetaja, tellija jne nimi)
   1. seotud tellimuse nr
   1. seotud asutus

   * Muud parameetrid peavad selguma detailanalüüsi raames.

1. Juhul kui kasutaja trükib otsingulahtrisse, peab süsteem talle alates kolmandast tähemärgist automaatselt pakkuma kuni viis populaarsemat otsisõna, märksõna või fraasi.

1. Infosüsteemis peavad olema valmis aruanded. Näiteks peab saama aruandesse siduda kokku tõlketellimuste ja tõlkijate andmeid või tellija ja tõlketellimuste andmeid. 

1. Kõikide infosüsteemis kasutatud andmete põhjal peab saama aruandlusvahendi abil koostada aruandeid ja raporteid. 

1. Süsteem peab võimaldama teha aruandeid tõlketellimuste, tõlkemälude, tõlkijate, toimetajate, tellijate kohta ning näha nendega seotud ajakulu, tähemärkide arvu, rahakulu jne. 

1. Peab saama koostada koondaruandeid nii asutuse, valitsemisala kui kogu riigi lõikes (aruanded). Aruandeid saab vaadata, trükkida ja salvestada.

1. Peab saama otsida tõlketellimuste juurde lisatud tekstifaili sisust.

1. Peakasutaja peab saama andmebaasi väljade nimekirjast valida endale sobivad väljad, mille alusel süsteem otsingutulemused nimekirjana väljastab. 

1. Peakasutaja peab saama süsteemis defineerida väljad, mille alusel kasutaja saab süsteemis otsingut teha.


## 1.6 Kalendri edasiarendus (Tellimuste kalender). Suulised tõlgid, broneerimine

1. Peab olema võimalik näha teostajate tellimustega hõivatuse astet

1. Suulistele tõlketellimustele teostajate otsimisel kasutatakse kalendrit, kus on näha kõik teostaja aktsepteeritud tellimused ja nende kuupäevad ning kellaajad

1. Tellimuste kalender teostajale - süsteem peab kuvama teostaja kalendri detailvaadet tööde lõikes
   * Kalendris on näha tellimuste kuupäevad ja kellaajad

1. Tellimuste kalender asutusele - süsteem peab kuvama asutuse kalendris kõiki selle asutuse tellimusi
   * Kalendris on näha, mis kuupäeval, mis kell ja kes tellimust täidab

1. Tõlkekorraldaja puhkuse korral peab süsteem saatma tellimuse tõlkekorraldaja asendajale




## 1.7 Tõlketööriista lisafunktsionaalsused (edasiarendused)

1. Peab olema võimalik MateCat'i olemasolevasse projekti XLIFFi üles laadida

1. Tõlketöö tähemärgipõhise analüüsi koostamise võimalused - analüüsida kas antud funktsionaalsus on vajalik

1. Lisada mitmekeelsuse tugi Matecat'i

1. Tõlke segmentide autori salvestamine/kuvamine Matecat'is - analüüsida kas on vajalik funktsionaalsus

1. MateCat masintõlkeanalüüsi kaasamine mahuarvestusse (CAT arvestus)

1. Alamtellimuse tõlkemälude vahetamisel peab süsteem koostama uue mahuanalüüsi ja/või tuleb luua Matecat'i järelanalüüsi funktsionaalsus. 

1. Süsteem peab võimaldama teha tõlgitud tellimusele järelanalüüsi ja selle põhjal arvutada töötasu

1. Luua eeltõlkefunktsionaalsus:
   1. XLIFFi eeltõlkefunktsionaalsuse võimaluste kaardistamine
   1. Eeltõlke välja eksportimise (pre-translate from TM / MT) võimaldamine


## 1.8 Tõlkemälu haldamise funktsionaalsuse loomine

### 1.8.1 Tõlkemälu haldamine 

1. Peab olema võimalik teha tõlkemälu uuendamise ettepanekuid.

1. Tõlkemälu uuendamise ettepanekuid peab saama teha iga kasutaja oma rollist sõltumata.

1. Tõlkemälu peab saama uuendada sõltumata tõlketellimuse olemasolust (nt tõlkemälu haldur leiab, et tõlkemälu vajab uuendamist ja laeb uuendamise failid süsteemi ise ehk uuendamise ettepanekud ei ole seotud süsteemis oleva tellimusega).

1. Tõlkemälude haldur peab saama loobuda tõlkemälu uuendamise ettepanekutest.

1. Tõlkemälusid peab saama jagada teiste kasutajatega (detailid on p 1.8.3)

1. Tõlkemälu saab jagada ainult vastava tõlkemälu haldur (omanik).

1. Peab olema võimalik joondada kokku algteksti ja sihtteksti segmentide kaupa (lähteteksti ja sihtteksti laused joondatakse paralleelseteks ühtseteks segmentideks ning transporditakse seejärel tõlkemälusse).



### 1.8.2 Tõlkemälu muutmine

1. Tõlkemälu muutmise õigus on tõlkemälu omanikul.

1. Tõlkemälu sisu (tõlgitud teksti) peab saama muuta.

1. Tõlkemälu (sisu) kohta peab olema võimalik edastada parandusettepanekuid.

1. Parandusettepanekuid peab saama edastada iga süsteemi kasutaja, kellele on tõlkemälu kasutamiseks kättesaadav.

1. Parandusettepanekute ülevaatamisel peab olema võimalik:
   * parandusettepanekust loobuda;
   * asendada vana tõlkeversioon uuega (vana versioon muutub nähtamatuks);
   * aktsepteerida uus tõlkeversioon lisaks olemasolevale (jäävad kehtima mõlemad versioonid). Sellisel juhul peab olema võimalik määrata tõlkeversiooni prioriteet (esimene, teine, kolmas, neljas, jne).

1. Parandusettepanekuid peab saama teha kõikide süsteemis olevate tõlkemälude kohta.

1. Tõlkemälu muutmise raames peab olema võimalik muuta tõlkemälu üldiseid parameetreid (keelesuunad, faili nimi jne) ning tõlkemälu sisu. Süsteemis peavad olema vähemalt järgmised valikud:
   1. parandusettepanekute ülevaatamine – teistelt kasutajatelt tulnud parandusettepanekute ülevaatamine (aktsepteerimine või nendest loobumine).
   1. Tõlkemälu sisu muutmine (tõlkemälu sisu muutmine, prioriteetide määramine jne).

   1. Tõlkemälu üldiste parameetrite muutmine (valdkond, keelesuunad jm).

1. Tõlkemälu sisu muutmisel kuvatakse kasutajale vähemalt järgmised andmed:
   1. algkeele ja sihtkeele tekstid;
   1. otsingu võimalus;
   1. „Asenda kõik“ valik.

1. Parandusettepanekuid peab saama kinnitada ühekaupa või kogu tekstis korraga.

1. Tõlkemälu sisu muutmisel tuleb vastav tegevus logida ka objekti muudatusena ja muutjana kuvada kasutajat, kes muudatuse tegi.



### 1.8.3 Tõlkemälu jagamine

1. Tõlkemälu jagamise/tagasivõtmise õigus on tõlkemälu omanikul.

1. Tõlkemälu peab saama jagada tõlkemälu lisamise hetkel ja hiljem haldamise moodulis (tõlkemälu üldiste parameetrite muutmise all).

1. Tõlkemälule peab olema võimalik määrata vähemalt järgmised staatused:
   1. suletud – tõlkemälu on kasutamiseks kättesaadav ainult tõlkemälu omanikule;
   1. avatud – tõlkemälu on kasutamiseks kättesaadav kõikidele kasutajatele;
   1. osaliselt avatud – tõlkemälu on jagatud teatud kasutajatega (või asutustega).

1. Peab olema võimalik möörata kas mäu jagatakse "loe" või "kirjuta" mäluna.

1. Tõlkemälu peab olema võimalik tagasi võtta.

1. Kasutaja peab saama lisada põhjuse tõlkemälu tagasivõtmise kohta. Tõlkemälu tagasivõtmise põhjus kuvatakse kasutajale, kellega tõlkemälu eelnevalt jagati.

1. Tõlkemälu tagasivõtmisel kinnitatud segmendid (tõlgitud tekst) ei muutu, kuid kinnitamata segmendid kaovad ära.

1. Tõlkemälude nimekirja peab saama eksportida.


### 1.8.4 Tõlkemälu liitmine

1. Tõlkemälusid peab olema võimalik liita. Näiteks liita üheks kõik eesti-inglise suunal olevad tõlkemälud, mis kuuluvad erinevatesse valdkondadesse.

1. Kasutaja peab saama liita kõik tõlkemälud, mis on temale kättesaadavad. Liitmisel:
   1. luuakse uus tõlkemälu ning määratakse kõik esialgsed parameetrid;
   1. vanad tõlkemälud säilivad, kuni neid pole kehtetuks tunnistatud;
   1. tuleb teha valik, kas tõlkemälude liitmisel säilitatakse kõik erinevad tõlkevasted või ainult viimatine (st kui ühele lausele on 10 erinevat tõlkeversiooni, siis mis nendega tehakse).

1. Tõlkemälusid ei ole võimalik lahutada.

* PS! Analüüsida kas eraldi liitmise funktsionaalsus on vajalik kuna tõlkemälude eksport/import on I etapis kaetud


### 1.8.5 Tõlkemälu kustutamine

1. Tõlkemälu kustutamise õigus on tõlkemälu omanikul.

1. Tõlkemälu kustutamisel peavad olema võimalikud vähemalt järgmised variandid:
   1. tõlkeversiooni kustutamine;
   1. kogu tõlkemälu kustutamine.

1. Tõlkemälu kustutamisel peab saama lisada põhjuse, miks tõlkemälu kustutatakse.

1. Tõlkemälu kustutamisel hoitakse tõlkemälu süsteemis 30 päeva. Tähtaja möödudes kustutatakse tõlkemälu süsteemist lõplikult.
   * Kuvada kasutajaliideses lõpliku kustutamise ootel tõlkemälusid (I etapp on süsteemis alles, kuid kasutajale pole need mälud kuvatud)


### 1.8.6 Tõlkemälude valdkonnad II+ etapis

1. Kaitseministeerium:
   1. riigikaitse.

1. Keskkonnaministeerium:
   1. riigi keskkonna- ja looduskaitse;
   1. maa ja ruumiandmekogud;
   1. loodusvarade kasutamine, kaitse, taastootmine ja arvestamine;
   1. keskkonnajärelevalve;
   1. ilmavaatlused, loodus- ja mereuuringud, geoloogilised, kartograafilised ja geodeetilised tööd.

1. Kultuuriministeerium:
   1. kultuur,
   1. sport,
   1. muinsuskaitse,
   1. kunst.

1. Majandus- ja kommunikatsiooniministeerium:
   1. riigi majanduspoliitika;
   1. tööstus,
   1. kaubandus,
   1. energeetika,
   1. elamumajandus,
   1. ehitus,
   1. transport,
   1. liikluskorraldus ja liiklusohutus;
   1. informaatika ja telekommunikatsioon (tehnoloogia).

1. Maaeluministeerium:
   1. maaelu,
   1. põllumajandus,
   1. kalanduspoliitika,
   1. loomakaitse ning taimekaitse.

1. Sotsiaalministeerium:
   1. riigi sotsiaalprobleemid;
   1. rahva tervise kaitse ja arstiabi;
   1. tööhõive,
   1. tööturg,
   1. töökeskkond ja töösuhted;
   1. sotsiaalne turvalisus;
   1. sotsiaalkindlustus.

1. Välisministeerium:
   1. riigi välispoliitika;
   1. välislepingud ja välismajandusega seotud küsimused.


* Nimekiri ei ole lõplik ning võib täieneda vastavalt vajadustele. Kõik nimetatud valdkonnad võivad omakorda jaguneda ka alavaldkondadeks.



## 1.9 Teavituste haldus kasutajaliidese kaudu

1. Süsteemi teavitused peavad olema seadistatavad:
   1. konkreetsete kasutajate juures;
   1. asutuse töövoo juures.

1. Kasutajale saadetud teavitusi peab saama kasutaja tasandil süsteemis vaadata

1. Süsteemi teavituste saatmist peab saama välja/sisse lülitada

1. Teavitusi (nende sisu) peab saama kohaldada kasutajaliidese kaudu 


### 1.9.1 Süsteemi peavad lisanduma järgmised teavitused:

1. Teavitused tõlkemälude muudatusettepanekute kohta
   1. Teavitused tõlkemälu omanikule
      * Tõlkemälu nr ${translationMemoryID} kohta on tulnud uued muudatusettepanekud. Ettepanekutega saate tutvuda siin: ${ProjectLink}”

1. Teavitused tellimuse kohta
   1. Tellijale saadetavad teavitused (II etapp saab ise sättida kas soovitakse või mitte, I etapp jäävad need välja, et mitte liigselt spämmida tellijat):
      * "Tellimus nr ${projectID} on teostaja poolt vastuvõetud ja töös. Tellimuse andmetega saab tutvuda siin: ${ProjectLink}”
      * "Tellimus nr ${projectID} on tõlgitud. Tellimuse andmetega saab tutvuda siin: ${ProjectLink}”
      * "Tellimus nr ${projectID} on toimetatud. Tellimuse andmetega saab tutvuda siin: ${ProjectLink}”



## 1.10 Avaandmete defineerimine ja eksportimise võimalused s.h anonüümimise võimalused mis arendadakse III etapis (analüüs II etapp)

Keskse tõlkekeskkonna avaandmete avalikustamise protsess, mille raames tuleb valitud objekti avaandmetele lisada metaandmed ja edastada avaandmete koosseis avaandmete portaalile

1. Avaandmete avaldamiseks luua tõlkekeskkonnas avaandmete moodul, mille eesmärgiks on perioodiliselt värskendada avaandmeteks kategoriseeritud andmeid ning teha need kättesaadavaks laiemale publikule avaandmete portaali kaudu
   * Detailsemalt on avaandmete avaldamise viis kirjeldatud [eelanalüüsi dokumendis](https://wiki.rik.ee/pages/viewpage.action?pageId=82484285) peatükis 3.3.9. Avaandmete eksportimise moodul.

1. Avaandmete avalikustamisel peab olema võimalik:
   1. valida objekt, mille andmeid soovitakse avaandmete portaalis avaldada;
   1. lisada valitud objektile metaandmeid. Kohustuslikud ja võimalikud metaandmed on kirjeldatud siin: [Teabevärav (eesti.ee)](https://avaandmed.eesti.ee/instructions/andmestiku-lisamine-muutmine-ja-kustutamine).

1. Avalikustada tuleb vähemalt järgmised andmed:
   1. Õigustõlkide nimistu
   1. Avalik tõlkemälu
   1. Asutuste andmed, kes tõlkeplatvormi kasutavad
   1. Statistika:
       1. palju lehekülgi on aastas/kokku tõlgitud
       1. palju lehekülgi on aastas/kvartalis tõlgitud erinevate keelesuundade lõikes
       1. palju lehekülgi on aastas/kvartalis tõlgitud erinevate asutuste lõikes

1. Andmete uuendamise sagedus sõltub asutuste töökorraldusest. Esialgu tuleb arvestada, et andmete uuendamine toimub järgnevalt:

Andmed | Uuendamise sagedus
-- | --
Õigustõlkide nimistu | Kord aastas
Asutuste andmed, kes tõlkeplatvormi kasutavad | Kord aastas
Avalik tõlkemälu | Kord kvartalis
Statistika | Kord kvartalis


5. Koostada anonümiseerimise võimaluste detailanalüüs

### 1.10.1 Märkused

1. Tõlkemälude metaandmete kirjeldamise puhul tuleb arvestada andmekirjelduse standardiga (https://avaandmed.eesti.ee/instructions/dcat-rakendusprofiil)
1. Tõlkemälude avaldamine ja avalikkusega jagamise plaanid Avaandmete portaalis (4. mai 2023). 
    1. Avaandmete portaal lähtub avaliku teabe seadusest. Seal on andmeid kahte tüüpi: piiratud andmed ja avalikustatud andmed. Sellest lähtuvalt on vaja lahendust ka edaspidi TV tõlkemälude avaldamiseks. Otsustasime, et I etapi TV lahenduses mälude jagamine avaandmetesse ei toimu automaatselt, vaid asutused peaksid ise oma mälusid Avaandmete portaali avalikuks kasutamiseks andma. Tõlkevärava II etapi jaoks analüüsime täpsemalt tehnilist lahendust, et seda automaatseks teha (sh et tulevikus mitte duubeldada mälusid Avaandmete portaalis ja Tõlkeväravas, mõlemaid hoitakse Riigipilves). 
    1. I etapi jaoks teeb Mari Peetris nö pilootprojektina katsetused seaduste mäludega. Infoks: Avaandmete portaal jagab Eesti avaandmeid ka teiste ELi riikidega (EU open data portal, seal võib olla teiste ELi riikide mälusid, millest võib ka meile kasu olla).



## 1.11 Avaliku sektori veebilehtede automaattõlge (uurida võimalusi koostööks NLTPga)

Uurida koostöövõimalusi Riikliku Keeletehnoloogiaplatvormiga (NLTP), et kasutada nende poolt välja arendatud veebilehtede automaattõlke moodulit

NLTP: [NLTP: Riiklik Keeletehnoloogiaplatvorm](https://nltp.ut.ee/products/website-translator/about) 

Veebilehtede tõlkimise koodibaas Githubis: [GitHub - tilde-nlp/website-translator: Website translation JS library for website localization](https://github.com/tilde-nlp/website-translator)

1. Süsteem peab võimaldama veebilehti erinevatesse keeltesse tõlkida ja tõlget sobivaks kohaldada



## 1.12 Teise masintõlkemootori integreerimine

Masintõlkemootori valik toimub vastavalt analüüsile. Valiku kriteeriumiteks on pakutav tõlkekvaliteet, toetatud keeled, töökiirus, kättesaadavus ja kasutamisele seatud limiidid

1. Süsteem võimaldab valida masintõlkemootori valdkonda ja masintõlke ning tõlkemälu prioriteete 

1. Süsteem võimaldab masintõlke domeeni automaattuvastust 
   * MTee’s on antud funktsionaalsus olemas

### 1.12.1 Masintõlke valdkonnad

1. Masintõlkemootorite valdkondade esialgne nimekiri:
   1. Õigusvaldkond
   1. Keskkond ja kultuur
   1. Haridus- ja sotsiaalvaldkond
   1. Majandus
   1. Üldine masintõlkemootor
   1. Kriisivaldkond
   1. Tervishoid

Valdkondade täpsem sisu defineeritakse detailanalüüsi käigus ja masintõlkemootorite loomisel. Keskse tõlkekeskkonna arhitektuurimudeli koostamisel on arvestatud asjaoluga, et keskkonnaga võib ühendada mitu mootorit korraga ja vajadusel neid jooksvalt juurde lisada.



## 1.13 "Ametnik ise tõlgib" funktsionaalsus

Ametnikule endale tõlkimiseks loodud töövoog (ülesanne) peab olema minimaalne ja lihtne, sisaldades vähimat võimaliku tegevuste arvu tõlketöö tegemiseks

1. Ametnik peab saama luua endale projekti ning määrata sellele lihtsustatud töövoogu kus ta ise on teostaja

1. Peab olema võimalik kasutada masintõlget oma projekti tõlkimisel (teksti ja faili tõlkimine)



## 1.14 Eesti keele grammatika kontrollija integratisoon tõlketööriistaga (EKT projektist)

EKT - Eesti keeletehnoloogia projekt

Eesti keele grammatika kontrollija on teenus mis teostab automaatset grammatika vigade parandust - [link](http://193.40.154.207/docs)


1. Analüüsida vajalikke muudatusi ja võimalikke kohandusi tõlketööriistas, et saavutada sujuv koostoimimine kahe süsteemi vahel





# 2. Võimalik üldnimekiri III etapi töödest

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


# 3. III+ etapi nõuded eelanalüüsist

**Allpool toodud nõuded on välja jäänud I ja II etapist. Analüüsida mida neist kaasata III+ etappi:**


## 3.1 Kasutajate ja rollide haldus

[TB-TP-089](https://wiki.rik.ee/requirements/KT/TB-TP-089) - [TP-KKH](https://wiki.rik.ee/requirements/KT/TP-KKH)

Ametniku kasutajakonto peab sulguma automaatselt siis, kui ametnik on töölt lahkunud. Vastavad andmed liiguvad süsteemi RTIP-i kaudu. 



## 3.2 Teavitused

Süsteemi peavad lisanduma järgmised teavitused:

1. Avaliku kasutaja teavitused 

   1. Teavitused projektide kohta
       * Teavitame, et Teie tõlkeprojekti "Nimetus" ei ole viimase kolme kuu jooksul kasutatud. Tõlkeprojekt kustutatakse süsteemi poolt automaatselt 10 päeva pärast. Kui soovite tõlkeprojekti kasutamist jätkata, palun logige sisse .... (link).

   1. Teavitused tõlkemälude kohta
       * Teavitame, et Teie tõlkemälu "Valdkond" ei ole viimase kolme kuu jooksul kasutatud. Tõlkemälu kustutatakse süsteemi poolt automaatselt 10 päeva pärast. Kui soovite tõlkemälu kasutamist jätkata, palun logige sisse .... (link).



## 3.3 Edasised liidestused

Väline CAT tool, järgmiste masintõlkemootorite (mudelite) integreerimine; Tõlkebüroodega liidestumine; Kvaliteedikontrolli tööriist; Terminibaaside lisamine - Esterm, IATE; Sõnastikud- EuroVoc; TM andmebaas - Euramis, Tõlkemälu asemel võib olla ka eTranslation liidestus, mis ongi ELi tekstide masintõlge - eTranslation või Eur-Lex;  Outlook; Dokumendihaldussüsteemid; Riigi Teataja; SAP; Avaandmete portaal; 




## 3.4 Tellimuste loomine, korraldamine ja tõlkimine (ehk sisemise tõlkimise tööriista kasutamist)
Kõnetuvastusmoodul, toimetamise funktsionaalsus, kvaliteedikontroll 

### Tõlketeenuse tellimine

[TB-TT-015](https://wiki.rik.ee/requirements/KT/TB-TT-015) Tellimuse failide lisamisel peab käivituma tekstianalüüs, mille tulemusena kuvatakse järgmised andmed:

toimetamise vajaduse märkimise võimalus (kui tegemist on kirjaliku tõlketellimusega)

valdkond


### Tõlketellimuse tõlkimine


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

### Tellimuse tagastamine 

[TB-TTPTT-001](https://wiki.rik.ee/requirements/KT/TB-TTPTT-001) Kasutaja peab saama tõlkemälu süsteemi üles laadida.

Tõlkemälude võimalikud formaadid on [TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058)

Tavakasutaja kõikide tõlkemälude maht saab olla kokku 1GB ( [TB-AK-023](https://wiki.rik.ee/requirements/KT/TB-AK-023) ). Ühe lisatava faili maht saab olla maksimaalselt 20MB. 

Ametniku tõlkemälu maksimaalne maht ei ole piiratud.




### Toimetamine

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


 
### [TP-TPS](https://wiki.rik.ee/requirements/KT/TP-TPS) - Tõlkimiseks kasutatavate funktsionaalsuste seadistamine (masintõlge, tõlkemälud, terminibaasid). 

[TB-TP-050](https://wiki.rik.ee/requirements/KT/TB-TP-050) Kasutajale tuleb kuvada süsteemiga liidestatud terminibaase ning kasutaja peab saama muuta terminibaaside valikut.



## 3.5 Anonümiseerimise teenus 

analüüs II etapp, arendus III etapp




## 3.6 Järgnevate masintõlkemootorite integreerimine

Lisame masintõlkemootoreid (I etapis ainult MTee), vaja täpsustada sihtkasutajatega.

II etapi tulem: Masintõlkemootori valdkonna valikuvõimalused ja masintõlke ning tõlkemälu prioriteedi valikuvõimalused

III etapi tulem: Tõlkemootori treeningmoodul



## 3.7 Tekstiliigi tuvastamise võimalused 
Teksti valdkonna tuvastamise tööriista implementeerimine



## 3.8 Sisu toimetamine 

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



## 3.9 Sõnastike haldamine 

[TB-TP-122](https://wiki.rik.ee/requirements/KT/TB-TP-122) Kasutaja peab saama luua sõnastikke. Süsteemis olevaid sõnastikke peab saama:

eksportida

importida

kustutada

muuta

[TB-TP-095](https://wiki.rik.ee/requirements/KT/TB-TP-095) Tõlkemälu sisu muutmisel või sõnastike terminite asendamisel tuleb vastav tegevus logida ka objekti muudatusena ja muutjana kuvada kasutajat, kes muudatuse tegi.




## 3.10 Tagasiside andmine 
[TP-TA](https://wiki.rik.ee/requirements/KT/TP-TA) - Süsteemi töö, võimaluste ning tõlkekvaliteedi kohta tagasiside andmine.

[TB-TP-085](https://wiki.rik.ee/requirements/KT/TB-TP-085) Tagasisidet peab saama anda iga süsteemi kasutaja sõltumata sellest, kas ta on või ei ole süsteemi sisse logitud.

[TB-TP-086](https://wiki.rik.ee/requirements/KT/TB-TP-086) Tagasiside andmisel peab olema võimalik:

lisada ekraanipilt

sisestada sõnum

paluda vastust oma tagasisidele (sellisel juhul peab kasutaja sisestama oma e-postiaadressi).

Märkus: tagasiside funktsioon peab töötama nagu Google translate'i tagasiside.

[TB-TP-087](https://wiki.rik.ee/requirements/KT/TB-TP-087) Tagasiside peab liikuma infosüsteemi omanikule või omanikumääratud kasutajatele.




## 3.11 Avalikkusele mõeldud protsessid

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



## 3.12 Lõppkasutajate koolitamine (sh teavituskampaaniad) 



# 4. III+ etapi nõuded I etapi detailanalüüsist 

Siin peatükis on loetletud ideed/nõuded mis selgusid I etapi kasutajaintervjuude käigus, kuid mis jäid II etapi arendusplaanist välja.

## 4.1 Bürokratti liidestamine TV-sse

1. Liidestus

1. Abitekste kasutada Bürokrati treeningtekstidena. Kui bürokratt ei suuda kasutaja küsimusele vastata, siis suunab küsimuse kasutajatoele. Vaadata üle mis formaadis me sõnastame kasutaajliidese abitekstid. 

## 4.2 Töövood

1. Kehvakvaliteediliste pdf dokumentide Word'i konverteerimine kui töövoo osa - pdf dokumente mida vaja Word'i konverteerida (kuna kvaliteet on halb, siis ilmselt manuaalse tööta ei ole võimalik seda lahendada). Tulevikus saaks määrata ühe kindla inimese, kes teeb tehnilist tööd.

1. Digiallkirjastatud dokumentide eeltöötlus - digiallkirjastatud dokumendid on vaja enne tõlkimist lahti pakkida.

1. Tõlgete digiallkirjastamine - Kohtutes tuleb kõik tõlked peale valmimist digiallkirjastada. Praegu tekitab see juurde omajagu lisatööd, ideaalis võiks tõlkija teha ka digiallkirjastamise CATis. 

1. Hinnapakkumiste küsimine töövoo osana- Tellija küsib hinda, Tõlkijad annavad hinna ja läheb tagasi tellijale. Kui on suuremahuliste tõlketööde tegemine, siis tahavad lisaks hinnale ka teist kriteeriumi juurde mille alusel pakkumust vastu võtta.

1. Edaspidine plaan võiks olla, et lähte keel võiks olla mitmes keeles - sisendkeele põhjal jaguneks tellimus mitmeks projektiks. (esialgu jagame sihtkeele põhjal).

1. Keelata failide alla laadimise (nagu nt MemoQs, ka see võimalus peaks Tõlkevärava CATis olemas olema) ja failid liiguksid edasi tagasi turvaliselt ainult serveris. See lahendus tõstaks oluliselt turvalisust. Praegu ei omata ülevaadet, kuhu ja kelle arvutisse fail alles jääb ning mis sellega edasi tehakse. 

1. Vandetõlkidele lisavajadus - falide edasi-tagasi saatmine: “muudetud/korrigeeritud” staatused võivad vajalikud olla

## 4.3 Hinnakirjad

1. Oma hinnakirjade seadistamise võimalused teostajatele ja tõlkebüroodele

1. Hinnakirja lisamine üleslaadides -  Kas saaks teha templiit faili? Seal oleks kirjas suund, hind, ühik. Kuidas välja näeb? Tellijad/tõlkijad lepivad kokku formaadi ja seda võiks küsida riigihanke lisana, Tõlkevärav toetaks selle üles laadimist. Mitu asutust ja Tõlkefirmad lepiksid omavahel kokku. Parima tava dokument luua? 

## 4.4 Liidestused

1. RTIP liidestus, et teha kooskõlastamist töövoo osana - Rahandusministeerium kooskõlastab RTIPis, hinnapakkumised lähevad sinna ja seal vaadatakse üle (ülevaatajateks on üldiselt tellija rollis oleva ametniku juht ja finantsjuht).






