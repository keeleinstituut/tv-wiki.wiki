# 1. II etapi sisend

Tõlkevärava II etapi arendustööd on jätk I etapis tehtud töödele, I etapi analüüsi dokumentatsioon on leitav: [Tõlkevärava Github'i](https://github.com/keeleinstituut/tv-wiki/wiki) Wiki alamlehtedel 1 kuni B24. 

Iga II etapi teema juurde (1.1-1.14) on lisatud ka täpsemad viited Wiki alamlehtedele kus on teemaga seonduv I etapi dokumentatsioon.

I etapi arenduse disain on leitav [Figmast](https://www.figma.com/file/VqCwED3Dymn7L1gGoAOK27/EKI-t%C3%B5lkev%C3%A4rav?type=design&node-id=0-1&mode=design).

**II etappi on planeeritud järgmised teemad**

1. Tehnilised arendustööd 2024 aastaks (I etapi kasutamise tagasiside baasilt parendused)
1. Kasutajate ja rollide haldus (edasiarendused: liidetused ja alternatiivsed sisselogimisviisid, B2B lahendus välistele tõlkebüroodele)
1. Tellimuste loomine, korraldamine, tõlkimine (edasiarendused)
1. Töövoogude seadistamise täiendavad võimalused (haldus kasutajaliidese kaudu)
1. Statistika vaatamine ja eksportimine (sh piiratud üld-otsing)
1. Kalendri edasiarendus (Tellimuste kalender). Suulised tõlgid, broneerimine
1. Tõlketööriista lisafunktsionaalsused (edasiarendused)
1. Tõlkemälu haldamise funktsionaalsuse loomine
1. Teavituste haldus kasutajaliidese kaudu
1. Avaandmete defineerimine ja eksportimise võimalused s.h anonüümimise võimalused mis arendadakse III etapis (analüüs II etapp)
1. Avaliku sektori veebilehtede automaattõlge (uurida võimalusi koostööks NLTPga)
1. Teise masintõlkemootori integreerimine
1. "Ametnik ise tõlgib" funktsionaalsus
1. Eesti keele grammatika kontrollija integratisoon tõlketööriistaga (EKT projektist)
1. Veebiliikluse analüütika tööriistade analüüs

* Nõuded, mis on planeeritud III etappi on leitavad siit: [III etapi nõuded](https://github.com/keeleinstituut/tv-tolkevarav/wiki/III--etapi-n%C3%B5uded)

## 1.1 Tehnilised arendustööd 2024 aastaks (I etapi kasutamise tagasiside baasilt parendused)

Tööd saab kokku leppida II etapi alguses. All pool on välja toodud mõningad arendused mis võiksid antud teema alla kategoriseeruda.

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Tellimused vaade](https://github.com/keeleinstituut/tv-tolkevarav/wiki/8.-Tellija-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-)#41-tellimused-projects-list-view)
   1. [Klassifikaatorid](https://github.com/keeleinstituut/tv-tolkevarav/wiki/2.-Klassifikaatorid,-baasfunktsionaalsus-(Klassifikaatorite-haldus-ja-k%C3%B5ige-vajalikumaid-klassifikaatorid))
   1. [Töövood, Camunda](https://github.com/keeleinstituut/tv-tolkevarav/wiki/9.-T%C3%B6%C3%B6voogude-teostusmoodul-(Vajalike-t%C3%B6%C3%B6voogude-seadistamine.-T%C3%B6%C3%B6voogude-haldus-kasutajaliidese-kaudu-v%C3%B5ib--puududa))
   1. [Asutuste loomine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/5.-Autoriseerimine,--kasutajate-lisamine-s%C3%BCsteemi-(Kasutajate-ja-rollide-haldus)#8-script-for-the-institution-and-user)
   1. [Abitekstid](https://github.com/keeleinstituut/tv-tolkevarav/wiki/B-24.-Kasutajaliidese-abitekstid)
   1. [Teostajate andmebaas](https://github.com/keeleinstituut/tv-tolkevarav/wiki/6.-Asutuse-peakasutaja-vaade#2-general-requirements-for-managing-translators-and-editors-vendors)
   1. [Auditlogid](https://github.com/keeleinstituut/tv-tolkevarav/wiki/B-21.-Auditlogid-(Tegevuste-logimine-ja-logide-vaatamise-v%C3%B5imalus))
   

1. Avalehe seadistamine
    * Kasutajad saavad valida millist infot nad avalehel näha soovivad

1. Tellimuste vaate (tulpade) seadistamine
    * Kasutajad saavad valida millist tellimuste infot nad tellimuste /alamtellimuste vaates näha soovivad
    * Luua kasutajate jaoks eelseadistatud ja salvestatud filtreerimisvalikud, et kasutaja saaks loendist valida oma eelistatud filtreerimisvaate, et ei oleks vajadust iga kord filtreid seadistada


1. Süsteemihalduri kasutajaliides. Võimalikud funktsionaalused millele läbi kasutajaliidese ligipääs luuakse:  
    1. klassifikaatorite haldus 
    1. süsteemiüleste töövoogude haldus
    1. asutuste kontode loomine
    1. muud süsteemiülesed seaded

1. Abitekstide kasutajaliideses haldamine
    1. Abitekste on võimalik lisada, muuta ja kustutada kasutajaliidese kaudu


1. Teostajate hinnakirja valuutade lisamine
    1. Teostajate andmebaasi hinnakirjades on võimalik valida rahaühikuks ka teisi valuutasid peale Euro

1. Auditlogide konfigureerimine
    1. Ausutus saab ise konfigureerida kas teatud auditlogid salvestatakse või mitte

1. Teostajate andmete alla failide üleslaadimise funktsioon (nt leping, allkirjastatud tööjuhis, CV vms)

1. Siltide kuvamine Teostajate andmebaasi ja Teostajate lisamine vaadetes. Kuvada kõiki silte tabeli vaates ilma ära lõikamata

1. Seadistatav bänner - hooldustööde bänner mida saaks kuvada kui hooldustööd on, peab olema ka muudetav, et saaks infot ajakohastada (lisatud 14.02.2024).




## 1.2 Kasutajate ja rollide haldus (edasi arendus: liidetused ja alternatiivsed sisselogimisviisid, B2B lahendus välistele tõlkebüroodele)

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Sisselogimine ja autentimine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/1.-Sisselogimine--&--autentimine-(Kasutajate-ja-rollide-haldus))
   1. [Rollihaldus](https://github.com/keeleinstituut/tv-tolkevarav/wiki/4.-Rollihalduse-moodul-(Kasutajate-ja-rollide-haldus))
   1. [Autoriseerimine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/5.-Autoriseerimine,--kasutajate-lisamine-s%C3%BCsteemi-(Kasutajate-ja-rollide-haldus))

1. B2B lahendus - süsteem peab võimaldama büroo tõlkekorraldajal asutustelt tulnud tellimusi oma tõlkidele edasi suunata (I etapis koordineerivad tõlketellimusi ainult asutuste tõlkekorraldajad)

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

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Tellija vaade, Tellimused, Alamtellimused](https://github.com/keeleinstituut/tv-tolkevarav/wiki/8.-Tellija-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [CAT tööriista liidestus](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-10.-CAT-t%C3%B6%C3%B6riista-liidestus)
   1. [Tõlkekorraldaja vaade](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-11.-T%C3%B5lkekorraldaja-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Tõlkemälud](https://github.com/keeleinstituut/tv-tolkevarav/wiki/7.-T%C3%B5lkem%C3%A4lude-haldusmoodul-(T%C3%B5lkem%C3%A4lude-genereerimine-ja-t%C3%B5lkem%C3%A4lude-allalaadimise-v%C3%B5imalus))
   1. [Teostaja vaade](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-13.-Teostaja:-T%C3%B5lkimise-vaade---CAT-tool-seadistamine-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Tellimuse tagastamine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-15.-Tellimuse-tagastamine-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Tellimuse vastuvõtmine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-16.-Tellimuse-vastuv%C3%B5tmine-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Masintõlge](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-17.-Masint%C3%B5lge,-Automaatt%C3%B5lke-moodul-(V%C3%A4hemalt-%C3%BChe-integreeritud-masint%C3%B5lkemootori-kasutamine))


1. Liidestus välise tõlketööriistaga ja tellimuste edastamine 
   * Peab olema võimalik tõlketellimust eksportida: kui välise süsteemiga on olemas liidestus, siis toimub tõlketellimuse ja tõlkemälude automaatne edastamine
   * Arutada kui oluline see on ja millises etapis vajalik!

1. Tellimuse failide lisamisel peab käivituma tekstianalüüs
   * Analüüsi tulemusena kuvatakse iga üksiku faili maht (sõnade ja/või tähemärkide arv)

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
   1. Otsing toimub süsteemis registreeritud koosseisuliste tõlkijate ja tõlkebüroode seast.
   1. Otsingu tulemuseks on nimekiri sobivatest koosseisulistest tõlkijatest/tõlkebüroodest või teavitus ressursi puudumise kohta.
   1. Kasutajale kohaldatud töövoogudes on salvestatud milliseid kasutajad külge määratakse, 
       * valitud kasutajatele päringu saatmise ajastamine
       * on seotud teemaga "Töövoogude seadistamise täiendavad võimalused" (p 1.4)

1. Eelseadistatud töövoogudes toimub automaatne tõlkemälude määramine 
   * Võimalus panna templiit töövoogudele teatud tõlkemälud külge või määrata mälud eelfiltreerimisega
   * On seotud teemaga "Töövoogude seadistamise täiendavad võimalused" (p 1.4)

1. Tellimuse tagastamisel peab kasutaja saama tõlkemälu süsteemi üles laadida 
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tekstianalüüsi tulemustes peab kuvama eelnevalt määratud seadistusi (kasutaja seadistustes):
   1. tõlkemälude ja masintõlke kasutamise prioriteedid 
   1. terminibaasid

1. Peab olema võimalik vahetada tõlkemälude ja masintõlke kasutamise prioriteete.

1. Peab olema võimalik manuaalselt valida Masintõlke valdkonda.

1. Peab olema võimalik edastada tõlkemälude uuendamise ettepanekud tõlkemälude omanikele.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekuid peab saama muuta.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekute edastamisel peab saama valida, kas ettepanekud saadetakse ainult tõlkemälu omanikule või uuendatakse ka kasutaja tõlkemälu.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Tõlkemälude uuendamise ettepanekute edastamisel saadab süsteem teavituse tõlkemälu omanikule, et tõlkemälu uuendamise ettepanekud on tulnud.
   * On seotud teemaga "Tõlkemälu haldamise funktsionaalsuse loomine" (p 1.8)

1. Mälu andmete vaates peab kasutaja nägema tõlkemälu autori/looja isiku nime.

1. Parandustööde tellimise edasiarendused (seotud B2B lahendusega teemas "Kasutajate ja rollide haldus" (p 1.2)):
   1. Parandustööde edastamisel peab süsteem tuvastama, kas tegemist on majasisese või tõlkebüroo (majavälise) tellimusega. 
   1. Süsteem peab majasisese tõlketellimuse parandustööde tellimused edastama koosseisulisele tõlkijale.
   1. Süsteem peab majasisese tõlketellimuse parandustööde tellimuse edastamisel saatma tõlkijale teavituse, et uus parandustööde tellimus on tulnud.
   1. Parandustööde tellimust (tõlgitud/toimetatud tõlketellimus koos parandussoovide kirjeldusega) peab olema võimalik edastada tõlkebüroole. Edastamine peab olema võimalik kahel viisil:
       1. liidestuse olemasolu korral otse liidestatud süsteemi
       1. liidestuse puudumise korral faili alla laadides.
   1. Parandatud majavälise tõlketellimuse tagastamisel saadetakse tellijale ja tõlkekorraldajale teavitus, et tellimus on parandatud.


## 1.4 Töövoogude seadistamise täiendavad võimalused (haldus kasutajaliidese kaudu)

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Töövood](https://github.com/keeleinstituut/tv-tolkevarav/wiki/9.-T%C3%B6%C3%B6voogude-teostusmoodul-(Vajalike-t%C3%B6%C3%B6voogude-seadistamine.-T%C3%B6%C3%B6voogude-haldus-kasutajaliidese-kaudu-v%C3%B5ib--puududa))
   1. [Tõlkekorraldaja vaade](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-11.-T%C3%B5lkekorraldaja-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Teostaja vaade](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-13.-Teostaja:-T%C3%B5lkimise-vaade---CAT-tool-seadistamine-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Tellimuse vastuvõtmine](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-16.-Tellimuse-vastuv%C3%B5tmine-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))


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
   * Lisada teostajatele võimalus saata töö eelmisesse ülesandesse
   * Kui tellijale teatud alamtellimuse töö ei sobi, siis parandustööde tellimisel peab saama alamtellimuste töövooge avada 

1. Peale alamtellimuse teostajatele saatmist peab tõlkekorraldajal olema võimalik teostajaid alamtellimuse ülesandele lisada ja neid sealt eemaldada

1. Ülesannete koondvaate edasiarendus - lisada keelesuundade filtrisse mitu keelepaari valikut.


## 1.5 Statistika vaatamine ja eksportimine (sh piiratud üld-otsing)

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Tõlketellimuste koondaruanne](https://github.com/keeleinstituut/tv-tolkevarav/wiki/6.-Asutuse-peakasutaja-vaade#5-exporting-translation-order-reports)

1. Peab olema võimalik teha kiirotsingut üle kogu infosüsteemi märksõna, isikute ja tõlketellimuse numbri põhjal.
   * Analüüsida asutuste ülese otsingu vajadust ning vajadusel viia see III etappi

1.  Otsingu tegemisel peab saama määrata:
    1. otsitakse ainult kasutajaga seotud asjadest
    1. otsitakse valitud asutusega seotud asjadest
    1. otsitakse üle kogu infosüsteemi

1. Peab olema võimalik näha statistikat tõlketellimuste lõikes ja mis oli nende tulemus (tõlgitud, toimetatud, parandatud jne). 

1. Peab olema võimalik otsingute tulemusi eksportida.  

1. Tõlkeabitööriistas: 
    1. peab saama otsida tõlgitavas, tõlgitud, toimetamata ja toimetatud tekstis, kommentaarides, avalikus ja isiklikus tõlkemälus, liidestatud sõnastikes (terminibaasidest ja isiklikust sõnastikust) 
    1. peab saama otsida konteksti
    1. peab olema võimalik otsida kõikidest varasemalt tõlgitud tekstidest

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

   * **Muud parameetrid peavad selguma detailanalüüsi raames.**

1. Juhul kui kasutaja trükib otsingulahtrisse, peab süsteem talle alates kolmandast tähemärgist automaatselt pakkuma kuni viis populaarsemat otsisõna, märksõna või fraasi.

1. Infosüsteemis peavad olema valmis aruanded. Näiteks peab saama aruandesse siduda kokku tõlketellimuste ja tõlkijate andmeid või tellija ja tõlketellimuste andmeid. 

1. Kõikide infosüsteemis kasutatud andmete põhjal peab saama aruandlusvahendi abil koostada aruandeid ja raporteid. 

1. Süsteem peab võimaldama teha aruandeid tõlketellimuste, tõlkemälude, tõlkijate, toimetajate, tellijate kohta ning näha nendega seotud ajakulu, tähemärkide arvu, rahakulu jne. 

1. Peab saama koostada koondaruandeid nii asutuse, valitsemisala kui kogu riigi lõikes (aruanded). Aruandeid saab vaadata, trükkida ja salvestada.

1. Peab saama otsida tõlketellimuste juurde lisatud tekstifaili sisust.

1. Peakasutaja peab saama andmebaasi väljade nimekirjast valida endale sobivad väljad, mille alusel süsteem otsingutulemused nimekirjana väljastab. 

1. Peakasutaja peab saama süsteemis defineerida väljad, mille alusel kasutaja saab süsteemis otsingut teha.


## 1.6 Kalendri edasiarendus (Tellimuste kalender). Suulised tõlgid, broneerimine

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Kalender](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-19.-Kalender)
   1. [Teostajate lisamine alamtellimuse ülesandele](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-11.-T%C3%B5lkekorraldaja-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-)#82-flow-adding-vendors-from-database)

1. Peab olema võimalik näha teostajate tellimustega hõivatuse astet

1. Suulistele tõlketellimustele teostajate otsimisel kasutatakse kalendrit, kus on näha kõik teostaja aktsepteeritud tellimused ja nende kuupäevad ning kellaajad

1. Tellimuste kalender teostajale - süsteem peab kuvama teostaja kalendri detailvaadet tööde lõikes
   * Kalendris on näha tellimuste kuupäevad ja kellaajad

1. Tellimuste kalender asutusele - süsteem peab kuvama asutuse kalendris kõiki selle asutuse tellimusi
   * Kalendris on näha mis kuupäeval, mis kell ja kes tellimust täidab

1. Tõlkekorraldaja puhkuse korral peab süsteem saatma tellimuse tõlkekorraldaja asendajale



## 1.7 Tõlketööriista lisafunktsionaalsused

All pool toodud funktsionaalsuste arendamiseks on vaja vabavaralise tõlketööriista MateCat'i koodibaasi muuta / edasiarendada.

* Teemaga seonduv dokumentatsioon I etapist:
   1. [CAT tööriist](https://github.com/keeleinstituut/tv-tolkevarav/wiki/A-10.-CAT-t%C3%B6%C3%B6riista-liidestus)

1. Peab olema võimalik MateCat'i olemasolevasse projekti XLIFFi üles laadida

1. Tõlketöö tähemärgipõhise analüüsi koostamise võimalused - analüüsida kas antud funktsionaalsus on vajalik

1. Lisada mitmekeelsuse tugi Matecat'i

1. Tõlke segmentide autori salvestamine/kuvamine Matecat'is - analüüsida kas on vajalik funktsionaalsus

1. Kaasata MateCat masintõlkeanalüüs mahuarvestusse (CAT arvestus)

1. Alamtellimuse tõlkemälude vahetamisel peab süsteem koostama uue mahuanalüüsi
   * Kui Matecat projekt on loodud, siis I etapis enam uut analüüsi ei koostata (Matecat baasfunktsionaalsus). On vaja funktsionaalsus, et vahetaeds juba loodud projektis tõlkemälusid, tuleks koostada ka uus analüüs.

1. Süsteem peab võimaldama teha tõlgitud tellimusele järelanalüüsi ja selle põhjal arvutama töötasu

1. Luua eeltõlkefunktsionaalsus:
   1. XLIFFi eeltõlkefunktsionaalsuse võimaluste kaardistamine
   1. Eeltõlke välja eksportimise (pre-translate from TM / MT) võimaldamine

1. Luua automaatne termini otsing tõlkeabitööriistas
   1. Süsteem peaks ise terminid leidma ja ära tundma ning pakkuma vasteid (termini vaates).


## 1.8 Tõlkemälu haldamise funktsionaalsuse loomine

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Tõlkemälud](https://github.com/keeleinstituut/tv-tolkevarav/wiki/7.-T%C3%B5lkem%C3%A4lude-haldusmoodul-(T%C3%B5lkem%C3%A4lude-genereerimine-ja-t%C3%B5lkem%C3%A4lude-allalaadimise-v%C3%B5imalus))


### 1.8.1 Tõlkemälu haldamine 

1. Tõlkemälude halduse vaates peab olema võimalik näha viimase impordi ajajälge ja imporditud segmentide arvu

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
   1. Parandusettepanekute ülevaatamine – teistelt kasutajatelt tulnud parandusettepanekute ülevaatamine (aktsepteerimine või nendest loobumine).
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

1. Peab olema võimalik määrata kas mälu jagatakse "loe" või "kirjuta" mäluna.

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

* **PS! Analüüsida kas eraldi liitmise funktsionaalsus on vajalik kuna tõlkemälude eksport/import on I etapis kaetud**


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

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Teavitused](https://github.com/keeleinstituut/tv-wiki/wiki/B-20.-Teavitusmoodul,--S%C3%B5numiteenus-(emailid))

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

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Teostajate andmebaas](https://github.com/keeleinstituut/tv-wiki/wiki/6.-Asutuse-peakasutaja-vaade#2-general-requirements-for-managing-translators-and-editors-vendors)
   1. [Tõlkemälud](https://github.com/keeleinstituut/tv-wiki/wiki/7.-T%C3%B5lkem%C3%A4lude-haldusmoodul-(T%C3%B5lkem%C3%A4lude-genereerimine-ja-t%C3%B5lkem%C3%A4lude-allalaadimise-v%C3%B5imalus))
   1. [Asutuse andmed](https://github.com/keeleinstituut/tv-wiki/wiki/6.-Asutuse-peakasutaja-vaade#6-managing-institutions-data)
   1. [Tõlketellimuste koondaruanne](https://github.com/keeleinstituut/tv-wiki/wiki/6.-Asutuse-peakasutaja-vaade#5-exporting-translation-order-reports)

Keskse tõlkekeskkonna avaandmete avalikustamise protsess, mille raames tuleb valitud objekti avaandmetele lisada metaandmed ja edastada avaandmete koosseis avaandmete portaalile

1. Avaandmete avaldamiseks luua tõlkekeskkonnas avaandmete moodul, mille eesmärgiks on perioodiliselt värskendada avaandmeteks kategoriseeritud andmeid ning teha need kättesaadavaks laiemale publikule avaandmete portaali kaudu
   * Detailsemalt on avaandmete avaldamise viis kirjeldatud [Avaandmete loomise ja avaldamise juhend](https://www.ria.ee/sites/default/files/documents/2022-11/Avaandmete-loomise-ja-avaldamise-juhend.pdf) peatükis 4.2 Avaandmete avaldamise viis.

1. Avaandmete avalikustamisel peab olema võimalik:
   1. valida objekt, mille andmeid soovitakse avaandmete portaalis avaldada;
   1. lisada valitud objektile metaandmeid. Kohustuslikud ja võimalikud metaandmed on kirjeldatud siin: [Bürokrat (kratid.ee)](https://www.kratid.ee/_files/ugd/7df26f_aa72d2833b514f20a07531d3b5bf3d9c.pdf).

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

1. Tõlkemälude metaandmete kirjeldamise puhul tuleb arvestada andmekirjelduse standardiga (https://f98cc689-5814-47ec-86b3-db505a7c3978.filesusr.com/ugd/0ed962_1be0fca15b73453d8f23363cb6760cc8.pdf)
1. Tõlkemälude avaldamine ja avalikkusega jagamise plaanid Avaandmete portaalis (4. mai 2023). 
    1. Avaandmete portaal lähtub avaliku teabe seadusest. Seal on andmeid kahte tüüpi: piiratud andmed ja avalikustatud andmed. Sellest lähtuvalt on vaja lahendust ka edaspidi TV tõlkemälude avaldamiseks. Otsustasime, et I etapi TV lahenduses mälude jagamine avaandmetesse ei toimu automaatselt, vaid asutused peaksid ise oma mälusid Avaandmete portaali avalikuks kasutamiseks andma. Tõlkevärava II etapi jaoks analüüsime täpsemalt tehnilist lahendust, et seda automaatseks teha (sh et tulevikus mitte duubeldada mälusid Avaandmete portaalis ja Tõlkeväravas, mõlemaid hoitakse Riigipilves). 
    1. I etapi jaoks teeb Mari Peetris nö pilootprojektina katsetused seaduste mäludega. Infoks: Avaandmete portaal jagab Eesti avaandmeid ka teiste ELi riikidega (EU open data portal, seal võib olla teiste ELi riikide mälusid, millest võib ka meile kasu olla).



## 1.11 Avaliku sektori veebilehtede automaattõlge (uurida võimalusi koostööks NLTPga)

* Teemaga seonduv dokumentatsioon I etapist: - 

Uurida koostöövõimalusi Riikliku Keeletehnoloogiaplatvormiga (NLTP), et kasutada nende poolt välja arendatud veebilehtede automaattõlke moodulit

NLTP: [NLTP: Riiklik Keeletehnoloogiaplatvorm](https://nltp.ut.ee/products/website-translator/about) 

Veebilehtede tõlkimise koodibaas Githubis: [GitHub - tilde-nlp/website-translator: Website translation JS library for website localization](https://github.com/tilde-nlp/website-translator)

1. Süsteem peab võimaldama veebilehti erinevatesse keeltesse tõlkida ja tõlget sobivaks kohaldada



## 1.12 Teise masintõlkemootori integreerimine

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Masintõlge](https://github.com/keeleinstituut/tv-wiki/wiki/A-17.-Masint%C3%B5lge,-Automaatt%C3%B5lke-moodul-(V%C3%A4hemalt-%C3%BChe-integreeritud-masint%C3%B5lkemootori-kasutamine))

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

* Teemaga seonduv dokumentatsioon I etapist:
   1. [Tellija vaade](https://github.com/keeleinstituut/tv-wiki/wiki/8.-Tellija-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))
   1. [Töövood](https://github.com/keeleinstituut/tv-wiki/wiki/9.-T%C3%B6%C3%B6voogude-teostusmoodul-(Vajalike-t%C3%B6%C3%B6voogude-seadistamine.-T%C3%B6%C3%B6voogude-haldus-kasutajaliidese-kaudu-v%C3%B5ib--puududa))
   1. [Tõlkekorraldaja vaade](https://github.com/keeleinstituut/tv-wiki/wiki/A-11.-T%C3%B5lkekorraldaja-vaade-(Tellimuste-loomine,-korraldamine-ja-t%C3%B5lkimine-))

Ametnikule endale tõlkimiseks loodud töövoog (ülesanne) peab olema minimaalne ja lihtne, sisaldades vähimat võimaliku tegevuste arvu tõlketöö tegemiseks

1. Ametnik peab saama luua endale projekti ning määrata sellele lihtsustatud töövoogu kus ta ise on teostaja

1. Peab olema võimalik kasutada masintõlget oma projekti tõlkimisel (teksti ja faili tõlkimine)



## 1.14 Eesti keele grammatika kontrollija integratisoon tõlketööriistaga (EKT projektist)

* Teemaga seonduv dokumentatsioon I etapist:
   1. [CAT tööriist](https://github.com/keeleinstituut/tv-wiki/wiki/A-10.-CAT-t%C3%B6%C3%B6riista-liidestus)

EKT - Eesti keeletehnoloogia projekt

Eesti keele grammatika kontrollija on teenus mis teostab automaatset grammatikavigade parandust - [link](http://193.40.154.207/docs)


1. Analüüsida vajalikke muudatusi ja võimalikke kohandusi tõlketööriistas, et saavutada sujuv koostoimimine kahe süsteemi vahel

## 1.15 Veebiliikluse analüütika tööriistade analüüs

* Avaliku TV osa veebiliikluse analüüs peaks toimuma Matoma, GA vm vahendiga. Analüüsida ja täpsustada vastavad nõuded (GPDR jms järgimine, kasutajatele vähene sekkumine st eelistatult nii et ei peaks nõusolekuid küsima jms).



## Täiendavad ideed (jaanuar 2024)
II või III etappi lisafunktsioonid
- Suulise töövoo puhul võimalus teostajal ise töö maht sisesatada ja salvestada (tõlkekorraldaja asemel, hetkel saab neid andmeid muuta vaid korraldaja korraldaja).
- 'Select all' ('Valik kõik') linnukese lisamine linnutatavatese loeteludesse, et suurema hulga andmete valimisel tööd kiirendada.
- EITS konfidentsiaalsus ja terviklus tasemele 3 (PPA 15.02.2024)
- tõlkija ühtlasi tõlkekorraldaja rollis: koosseisuline tõlkija peaks saama mahtu (nt tähemärke) lisada jms mugavalt, näiteks otse oma ülesande alt (Kadi PPAst täpsustab, arutelu garantiikoosolekul 5. september 2024).
- Tellimusele või alam-tellimusele lisastaatus: võimalus sisseostetava tõlke puhul lisada teostatud töödele "arveldamisel" ja "arveldatud" staatused (PPA).
- Tellimuse esitamisel tõlkekorraldaja rippmenüüs või väljal ainult ühe nime kuvamise võimalus või tellija eest välja peitmise võimalus. Eesmärk oleks, et tellijale ei kuvata rippmenüüs kõiki teostajaid, kellel on antud ka tellimuse korraldamise õigus (PPA)
- Võimalus jagada alamtellimusi mitme tõlkekorraldaja vahel või luua näiteks alamtellimusest uus peatellimus (PPA)
- Võimalus muuta esitatud tellimuse tüüpi ja keeli ning keelesuundi enne tellimuse teostajale saatmist (PPA)

