# Kasutusjuhend

[START]
## Kasutajate haldus

**Kasutaja lisamine**

Uute kasutajate lisamiseks klõpsa nupule „Lisa kasutajad“. Kasutaja(te) lisamiseks süsteemi tuleb importida kasutaja(te) andmed CSV-failiga. Laadi mall alla siit ([kasutajad_utf.csv](https://github.com/keeleinstituut/tv-tolkevarav/files/15483853/kasutajad_utf.csv)). Pane tähele, et kasutaja meiliaadress ei tohi sisaldada täpitähti.

**Kasutaja andmete haldamine**

Kasutajate andmete haldamiseks tuleb klõpsata valitud kasutaja kasutajakonto ID-lingile.  Kasutaja kontaktandmete vaates saab teha järgmist:
* määrata tema tööaegu,
* lisada puhkuseid,
* muuta kasutaja nime, meiliaadressi, telefoninumbrit ja üksust,
* muuta tema konto rolli (juurdepääsuõiguseid) ning
* kontot deaktiveerida/arhiveerida.



**Aktiveerimine/arhiveerimine**

Konto deaktiveerimisel kasutaja juurdepääsuõigused peatatakse ja tema roll(id) võetakse ära. See sobib kasutaja juurdepääsu ajutiseks peatamiseks. Kui pole soovi kontot hiljem taas aktiveerida, siis tuleks kasutaja konto arhiveerida.  
Kui kasutaja konto deaktiveeritakse ja kasutaja pole ise oma poolikuid töid kolleegidele suunanud, siis on vaid vastavate õigustega kasutajal juurdepääs tema poolikutele tellimustele, alamtellimustele ja ülesannetele. Deaktiveeritud konto aktiveerimiseks tuleb klõpsata nupule „Aktiveeri konto“ ja kontole määrata roll. Kasutaja juurdepääs taastatakse ja ta näeb endaga seotud tellimuste, alamtellimuste või ülesannete ajalugu, kui tema uus roll seda lubab.  
Aktiveeritud/deaktiveeritud kasutajale ei saa uut kontot samas asutuses luua. Arhiveeritud kasutajaga seotud isikukoodile saab uue konto luua: süsteemis luuakse uue unikaalse identifikaatoriga konto, mis on kasutaja isikukoodiga seotud ja sellega seotakse ka kõik uued tellimused (vana kontoga seotud tellimusi selle kontoga ei seota).

[END]

[START]
## Kasutajate lisamine

Kasutaja lisamiseks süsteemi tuleb importida kasutaja andmed CSV-failiga. Laadi faili mall alla siit ([kasutajad_utf.csv](https://github.com/keeleinstituut/tv-tolkevarav/files/15483853/kasutajad_utf.csv)). Kasutaja(te) lisamine töötab vaid selle malliga.
Kasutaja konto loomiseks tuleb failis kasutaja(te) andmetega täita vajalikud andmeväljad. Pärast faili üleslaadimist tuleb kontrollida, et kõik andmed oleksid korrektsed ja vajadusel parandada vead. Kui kõik andmed on korrektsed, siis klõpsa „Salvesta ja saada teavitused“ nupule. Seejärel saavad kõik uued kasutajad teate, et neile on loodud konto Tõlkeväravas.

[BREAK]

Soovitus: igal asutusel peaks olema vähemalt kaks asutuse peakasutajat.

[END]

[START]

## Rollihaldus

Soovitame Tõlkeväravasse luua järgmised rollid:  

* teostaja;  
* tõlkekorraldaja;  
* asutuse peakasutaja.  

[BREAK]

Iga asutuse peakasutaja saab luua uusi rolle, rolle kustutada ja ümber nimetada. Asutuse rollidele antud privileege saab muuta vaid asutuse peakasutaja. Rollide arv, nendega seotud privileegid ja rollide nimetused võivad erineda sõltuvalt asutuse vajadustest.

[BREAK]

Rollide haldamisega seotud privileegid:  
* „Rollihalduse tabeli vaatamine“ – lubab rollide tabelit vaid vaadata;  
* „Rolli lisamine süsteemi“ – lubab rollide tabelise lisada juurde uusi rolle;  
* „Rolli muutmine (privileegide lisamine/ eemaldamine)“ – lubab olemasolevate rollide privileege muuta;  
* „Rolli kustutamine“ – lubab olemasolevaid rolle kustutada.  

[BREAK]

Link rollide seadistamise näidisele, mis aitab rolle luua ja seadistada:
[Rollide-privileegide-tabel-väliste-partnerite-institutisioon_02.06.2026 2.xlsx](https://github.com/user-attachments/files/29599067/Rollide-privileegide-tabel-valiste-partnerite-institutisioon_02.06.2026.2.xlsx)

Märkus. Igale kasutajale tuleb määrata ainult üks roll. See välistab olukorra, kus ühele kasutajale määratud erinevate privileegidega rollid sattuvad teineteisega vastuollu.



[END]

[START]

## Tellimused

Tellimuste lehel kuvatakse kõiki sisseloginud kasutajaga seotud tellimusi.
Kui kasutajale on antud õigus näha ka asutuse teisi tellimusi, siis saab eemaldada linnukese valikust „Soovin näha vaid oma tellimusi“ ja seejärel kuvatakse kõiki tellimusi.
Lisaks saab tellimusi filtreerida tellimuse ID, viitenumbri, keelesuuna, tüübi, siltide, staatuse, maksumuse, tähtaja, loomisaja, algusaja ja tellija järgi.

[BREAK]

**Tellimuste staatused**  
- Uus – tellija loodud uus tellimus  
- Registreeritud – tõlkekorraldajale töösse registreeritud tellimus  
- Tühistatud – tühistatud tellimus  
- Tellijale edastatud – tellijale saadetud valmis tellimus  
- Tagasi lükatud – tellija poolt tagasi lükatud ja parandamist vajav valmis tellimus  
- Parandatud – tellijale saadetud parandatud valmis tellimus  
- Vastu võetud – tellija poolt vastu võetud valmis tellimus

[END]


[START]

## Minu ülesanded

Minu ülesannete lehel kuvatakse kõiki sisseloginud kasutajaga seotud ülesandeid. Võimalik on vaadata aktiivseid ja ootel ülesandeid ning teostatud ülesannete ajalugu. Lisaks saab ülesandeid filtreerida ID, viite, keelesuuna, maksumuse, tüübi, siltide, tähtaja, loomisaja, algusaja ja tellija järgi.


[END]

[START]

## Tellimuse detailid

Tellimuse detailide all kuvatakse tellimuse üldandmeid, alamtellimuste andmeid ja tellimuse lähte-ja valmisfaile.
Pärast tellimuse loomist, ei saa tellimuse detailandmetes muuta tellimuse tüüpi, lähtekeelt ja sihtkeelt. Pärast tellimuse loomist saab tellimuse detailandmete all teha muudatusi viitenumbri ja erijuhiste väljal ning muuta tellimuse valdkonda, tähtaega, silte ja failide loendit.
Tellimusega seotud alamtellimusi saab töösse saata tõlkekorraldaja rolliga kasutaja või kasutaja, kellele on antud privileeg „Tõlketellimuse korraldamine“.

[BREAK]

**Tellimuse detailide muutmine**

Tõlkekorraldaja rolliga (või privileegiga „Tõlketellimuse korraldamine“) kasutaja saab tellimust ja sellega seotud alamtellimust hallata.


[BREAK]

**Alamtellimuse üldandmete muutmine**

Alamtellimus(ed) on loodud tellimuse üldandmetes määratud tellimuse tüübi järgi ning üldandmetesse lisatud lähtekeele ja sihtkeel(t)ega. Sõltuvalt valitud teenuse tüübist saab tõlkekorraldaja alamtellimuse all teha järgmist.
* Valida teostajate andmebaasist ülesannetele teostajad (tõlkijad, tõlgid, toimetajad, tõlkebürood jt) ja saata tööpäring teostajatele.
* Teostajate valmis tööfaile alla laadida, kontrollida ja tellijale suunata. Seda sammu saab ka vahele jätta: sõltuvalt tellimuse tüübi sätetest saadab süsteem teostajate valmisfailid otse tellijale. Tellimuse tüüp, mille nimes on ülevaatus (nt „Tõlkimine, Ülevaatus“), on mõeldud selleks, et teostaja poolt süsteemi üles laaditud valmisfailid saaks tõlkekorraldaja enne tellijaga jagamist ise üle vaadata ja väljastuseelse kontrolli teha. Lisaks saab tõlkekorraldaja valida, milliseid faile tellijaga jagada. Selleks on valmisfailide loendis tulp „Tellijaga jagatud“, mis võimaldab vaid sobilikke valmisfaile tellijaga jagada.

[END]


[START]

## Teostajate andmebaas

Teostajate andmebaasis kuvatakse kõik asutuse kasutajad, kes on teostajate andmebaasi lisatud. Uute teostajate süsteemi lisamiseks või olemasolevate teostajate eemaldamiseks tuleb klõpsata menüüst „Teostajate andmebaas“ nupule „Lisa/eemalda teostajaid“.

Teostaja konto andmete vaates saab hallata temaga kokkulepitud keelepaare ja oskusi.

Tõlkevärava kasutajakontod on seotud kasutaja isikukoodi ja nimega. Teostajate andmebaasi lisatud kasutajatele on võimalik lisada ka „Lepingupartneri ärinimi“. Kui teenust osutab FIE, OÜ, vms ja mitte eraisik või põhikohaga töötaja, siis saab teostajale lisada ka ärinime või viite koostöövormile. 

[BREAK]



[START]

## Ülesanded
Ülesannete lehel kuvatakse kõiki sisseloginud kasutajaga seotud aktiivseid ülesandeid.

[END]


[START]

**Mida on tõlketööriistaga tõlkimiseks vaja?**  
Tõlkevärava tõlketööriist on veebipõhine. Sellega saab töötada vaid veebibrauseris ja arvutis peab olema internetiühendus, et luua ühendus tõlkemälu, masintõlkemootori ja Ekilexiga.

**Mis juhtub, kui internetiühendus katkeb?**  
Tõlkevärav on mõeldud kasutajatele, kellel on internetiühendus.
Ajutise internetiühenduse katkemise korral saab siiski kuni 20 segmenti tõlkida. Tõlkevärav sünkroonib tõlgitud segmendid, kui ühendus taastub.  



### Kiirklahvide otseteed  

**Nipid kiiremini töötamiseks**  
Tõlkevärava tõlketööriistas saab kasutada otseteena kiirklahve. Vormindamise ja funktsionaalsuste otseteede tundmaõppimine aitab tõlkijal olla produktiivsem ja kiiremini tõlkida. Otseteede nimekirja saab avada, klõpsates tõlketööriista kasutajaliidese ülemisel kolme punktiga tähistatud nupule „Kiirklahvid“.  



### Tõlke allalaadimine tõlketööriistast

Tõlketeksti saab alla laadida alamtellimuse vaates kolme täpiga ikoonist avanevast allalaadimise nupust **„Laadi alla valmis tõlge“**. 

![Tõlke allalaadimine_tellimuse vaates](https://github.com/keeleinstituut/tv-tolkevarav/assets/119607967/bca5faa0-1a98-4007-955d-ac857495ca9c)

Enne valmis tõlke alla laadimist veendu, et kõik segmendid on tõlgitud (edenemise riba on jõudnud 100%-ni) ja lahendatud on kõik QA probleemid.
Kui tõlkimisesse saadeti DOCX-fail, siis laaditakse alla tõlgitud DOCX-fail jne. Kui lähtefaile oli rohkem kui üks, siis laaditakse need kõik alla pakitud zip-kaustana. St ülesandest ei ole võimalik üksikuid faile eraldi alla laadida. Saab alla laadida kõik failid korraga.

[END]

[START]

## Tellimuste aruande eksport

Tellimuste andmete töötlemiseks saab need Tõlkeväravast välja eksportida. Määrata tellimuste periood ja soovikorral ka tellimuste staatus. Staatust ei pea valima. Kui jätta see valik tegemata, siis tellimuste aruandesse eksporditakse kõik valitud perioodi tellimused.

[BREAK]

Eksporditav fail on CSV-fail. Andmete eksportimine võib olla vajalik perioodikokkuvõtete koostamiseks, statistika tegemiseks jms.

[END]

[START]

## Asutuse andmete haldamine

Asutuse andmetes saab muuta järgmisi üldandmeid: asutuse nimetus, asutuse lühend, meiliaadress, telefoninumber. Tõlkevärav kasutab asutuse lühendit tellimustele numbri loomisel.

**Tööajad ja puhkepäevad**  
Asutuse andmetes saab määrata ja muuta asutuse tööaegu ja puhkepäevi. Asutuse tööajad ja puhkepäevad määratakse vaikimisi ka kõikidele asutuse kasutajatele. Soovi korral saab kasutaja andmete all neid muuta, kui need erinevad asutuse omadest.

**Üksused**  
Asutuse andmete all saab luua ja muuta asutuse üksusi. Üksusi saab kasutada kasutajate kontaktandmetes, et eristada/filtreerida ja grupeerida erinevate üksuste kasutajaid.   

**Auditlogi sätted**  
Vaikimisi säilitatakse Tõlkevärava auditlogisid süsteemis 730 päeva. Asutus saab seda perioodi soovi korral pikendada.  


[BREAK]

[END]

[START]

## Asutuse andmete haldamine

**Asutuse andmete haldamine**
Asutuse andmetes saab muuta järgmisi üldandmeid: asutuse nimetus, asutuse lühend, üldine meiliaadress, telefoninumber. Soovitame lisada siia kontaktandmed, millelt tellija seoses päringute ja tellimustega ühendust saab võtta.  

**Tööajad ja puhkepäevad**
Asutuse andmetes saab määrata ja muuta asutuse tööaegu ja puhkepäevi. Asutuse tööajad ja puhkepäevad määratakse vaikimisi ka kõikidele asutuse kasutajatele. Soovi korral saab kasutaja andmete all neid muuta, kui need erinevad asutuse omadest.  

**Üksused**
Välisel teostajal puuduvad üksused.** 

**Auditlogi sätted**
Vaikimisi säilitatakse Tõlkevärava auditlogisid süsteemis 730 päeva.

**Azure OpenAI sätted**
Keeletööriistade lehel saab Tõlkevärava kasutaja masintõlkida teksti või faili. Süsteemi saab lisada Azure OpenAI (Copilot) (Microsofti suur keelemudel; asutusepõhine litsents) litsentsi. Copiloti kasutamiseks tuleb asutuse peakasutajal Azure OpenAI API võti Tõlkeväravasse lisada.


[START]

## Auditlogid

Logide kuvamiseks ja .csv faili eksportimiseks tuleb määrata parameetrid, mille kohta andmeid otsitakse.  
Logisid säilitatakse 731 päeva.

[BREAK]

[END]