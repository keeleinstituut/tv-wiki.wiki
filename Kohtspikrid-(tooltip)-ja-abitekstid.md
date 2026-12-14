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
Kui kasutaja konto deaktiveeritakse ja kasutaja pole ise oma poolikuid töid kolleegidele suunanud, siis on vaid vastavate õigustega kasutajal juurdepääs tema poolikutele tellimustele, alamtellimustele ja ülesannetele. Deaktiveeritud konto aktiveerimiseks tuleb klõpsata nupule „Aktiveeri konto“ ja kontole määrata rollid. Kasutaja juurdepääs taastatakse ja ta näeb endaga seotud tellimuste, alamtellimuste või ülesannete ajalugu, kui tema uus roll seda lubab.  
Aktiveeritud/deaktiveeritud kasutajale ei saa uut kontot samas asutuses luua. Arhiveeritud kasutajaga seotud isikukoodile saab uue konto luua: süsteemis luuakse uue unikaalse identifikaatoriga konto, mis on kasutaja isikukoodiga seotud ja sellega seotakse ka kõik uued tellimused (vana kontoga seotud tellimusi selle kontoga ei seota).
Kui konto on olnud deaktiveeritud või arhiveeritud üle 3 aasta, eemaldatakse kasutaja isikuandmed tellimustest ja tema nime asemel kuvatakse „Kustutatud kasutaja“ (vt peatükki „Andmete säilitamine ja kustutamine“).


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
* tellija;    
* teostaja;  
* tõlkekorraldaja;  
* asutuse peakasutaja.  

[BREAK]

Iga asutuse peakasutaja saab luua uusi rolle, rolle kustutada ja ümber nimetada. Asutuse rollidele antud privileege saab muuta vaid asutuse peakasutaja. Rollide arv, nendega seotud privileegid ja rollide nimetused võivad erineda sõltuvalt asutuse vajadustest.

[BREAK]

Rollide haldamisega seotud privileegid:  
* „Rollihalduse tabeli vaatamine“ – lubab rollide tabelit vaid vaadata;  
* „Rolli lisamine süsteemi“ – lubab rollide tabelisse lisada juurde uusi rolle;  
* „Rolli muutmine (privileegide lisamine/ eemaldamine)“ – lubab olemasolevate rollide privileege muuta;  
* „Rolli kustutamine“ – lubab olemasolevaid rolle kustutada.  

[BREAK]

Link rollide seadistamise näidisele, mis aitab rolle luua ja seadistada: [Rollide-privileegide-tabel_10.04.2026.xlsx](https://github.com/user-attachments/files/26626699/Rollide-privileegide-tabel_10.04.2026.xlsx)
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
- Tagasi lükatud – tellija poolt tagasi lükatud valmis tellimus  
- Parandatud – tellijale saadetud parandatud valmis tellimus  
- Vastu võetud – tellija poolt vastu võetud valmis tellimus

[END]

[START]

## Tellimuse lisamine

Tellimuse lisamisel on oluline määrata tellimusele järgmised parameetrid.
 - Määrata **tellija**, kelle nimele tellimus vormistatakse ja kellele valmis tellimus tagasi saadetakse.
 - Määrata tõlkekorraldaja, kellele tellimus suunatakse. Selle välja võib tühjaks jätta. Teatud juhtudel ei saa tõlkekorraldajat valida, sest see võimalus on süsteemi poolt keelatud.
 - Määrata tuleb **tellimuse tüüp**. See on teenus, mida tellitakse. Tellimuse tüüpi ei saa muuta pärast tellimuse loomist.
 - Määrata tellimuse sisule vastav **valdkond**.
 - Märkima peab, kas tellimus on tundlik või mitte. Kui tellimus sisaldab juurdepääsupiiranguga teavet, siis vali „Jah“.
 - Määrata tellimusele soovitud **valmimise aeg**.
 - Kirjutada tõlkekorraldajale tellimuse erijuhised (näiteks info tõlke vormistamise ja kasutatava sõnavara kohta või muud vajalikud juhised).
 - Sisestada viitenumber (andmereale võib märkida tellimuse nimetuse, numbri, töö sisule viitava info vms).
 - Määrata **lähtekeel ja sihtkeel(ed)**. Valitud keeli ei saa muuta pärast tellimuse loomist.
 - Lisada tõlgitav(ad) fail(id).
 - Lisada soovi korral abifail(id) ja määrata tüüp (abifail, stiilijuhis või terminibaas). Abifail on materjal, mis võib tellimuse teostamisel olla vajalik (nt varasemad tõlked, lähtefailiga seotud dokumendid või muu taustamaterjal).

Osasid tellimuse parameetreid ja faile saab hiljem tõlkekorraldaja vajadusel muuta ja täiendada.

[BREAK]

Tellimusega seotud üksikasjad.

**1. Tellimuse tüüp**  
Tellimuse tüüpide loetelus on valik teenustest, mida saab tellida. Sõltuvalt valitud tellimuse tüübist seadistatakse tellimusele soovitud töövoog. Tellimuse tüübi lühendit kasutatakse osana tellimuse ID genereerimisel. Loetelu teenuse tüüpidest ja nende lühenditest:  
- Suuline tõlge – S  
- Järeltõlge – JÄ  
- Sünkroontõlge – SÜ  
- Viipekeel – VK  
- Tõlkimine(CAT), Ülevaatus – T  
- Tõlkimine(CAT) – T  
- Tõlkimine, Ülevaatus – T  
- Tõlkimine – T  
- Toimetamine, Ülevaatus – TO  
- Toimetamine – TO  
- Toimetatud tõlge, Ülevaatus – TO  
- Toimetatud tõlge – TT  
- Tõlkimine(CAT), Toimetamine, Ülevaatus – TT  
- Tõlkimine(CAT), Toimetamine – TT  
- Tõlkimine, Toimetamine, Ülevaatus – TT  
- Tõlkimine, Toimetamine – TT  
- Käsikirjaline tõlge, Ülevaatus – KT  
- Käsikirjaline tõlge – KT  
- Terminoloogia töö – TR  
- Vandetõlge (CAT), Ülevaatus – VT  
- Vandetõlge (CAT) – VT  
- Vandetõlge, Ülevaatus – VT  
- Vandetõlge – VT

[BREAK]

Sulgudes **lühend CAT** tellimuse tüübi nimes viitab sellele, et teenuse osaks on kirjalik tõlkimine tõlketööriistas. Mh saab kasutada tõlkemälusid, terminibaase ja masintõlget. Ilma lühendita CAT tellimuse tüüpidele ei ole tõlketööriista liidestatud. 


**2. Valdkond**  
Valdkondi kasutatakse Tõlkeväravas nii tellimuste all kui ka tõlkemälude all. Valdkonda saab määrata tellimustele ja tõlkemäludele. Loetelu valdkondadest ja nende lühenditest:  
- Arhiivindus – ARH  
- Avalik kord ja sisejulgeolek – ASP  
- Eelarvepoliitika – EAP  
- Finants– ja kindlustuspoliitika – FKP  
- Haridus – HAR  
- Justiitshalduspoliitika – JHP  
- Kinnisvara– ja osaluspoliitika – KOP  
- Kodakondsuse, rände ja identiteedihaldus – KRI  
- Kriisireguleerimine ja päästetööd – KPT  
- Kriminaalpoliitika – KRP  
- Maksu– ja tollipoliitika – MTP  
- Noorte– ja keelepoliitika – NKP  
- Õiguspoliitika – ÕIP  
- Piirivalve – PRV  
- Rahvastiku– ja perepoliitika – RPP  
- Riigiraamatupidamine – RRP  
- Riiklik statistika – RST  
- Seadusetõlked – SET  
- Teadus – TEA  

[BREAK]
**3. Tundlik**  
Kohustuslik on  märkida, kas tellimus ja selle juurde lisatud failid sisaldavad isikuandmeid või muud juurdepääsupiiranguga teavet. Valik määrab, millistesse tõlkemäludesse tellimuse tõlkeid tohib salvestada ja kui kaua neid tõlkeid tõlkemälus säilitatakse. Vt rohkem teavet peatükist „Juurdepääsupiiranguga teave“.

**4. Tähtaeg**  
Tähtaeg viitab tellimusele määratud valmimise ajale.
Suulise tõlke puhul saab tellimusele määrata algusaja ja tähtaja.

**5. Erijuhised tellimuse kohta**  
Igale tellimusele võib kaasa panna ka juhiseid. Need on mõeldud tõlkekorraldajale, tõlkijale/tõlgile ja/või toimetajatele. 

**6. Viitenumber**  
Tellimuse viitenumbri reale saab sisestada tellimuse nimetuse või numbri, mille järgi saab tellimust hiljem süsteemis sortida. Sõltuvalt asutusest võib viitenumbri lisamise süsteem ja kord erineda.

**7. Lähtekeel**  
Valida saab ühe lähtekeele. Kui soovitakse tõlkida mitmest lähtekeelest, siis tuleks luua eraldi tellimused. Pärast tellimuse loomist ei saa lähtekeelt muuta.

**8. Sihtkeel**  
Valida saab ühe või mitu sihtkeelt. Iga keele kohta luuakse tellimuse alla eraldi keelepaaripõhine alamtellimus. Pärast tellimuse loomist ei saa keelevalikut muuta.

**9. Lähtefailid**  
Kirjaliku tellimuse puhul saab lisada järgmisi faililaienditega dokumente: .pdf, .doc, .docx, .odt.xls, .xlsx, .png, .rtf, .odt, .txt, .html, .xml, .csv, .asice ja .bdoc. Tõlkeväravas töötab tekstituvastus vaid teatud tüüpi masinloetavate failide peal (nt .docx, .xlsx, .txt jms).
Dokumentide tõlkimiseks, mille faililaiend on .pdf, .jpg, .eml, .png vms, peab tõlkekorraldaja/tõlketeenuse osutaja tekstifail tõlkimiseks ise ette valmistama ja vormistama. Neid ei saa otse tõlketööriista importida.

**10. Abifailid**  
Tellimusega saab kaasa panna mistahes abimaterjale. Abifailile saab määrata soovi korral ka tüübi: abifail, stiilijuhis või terminibaas. Sõltuvalt asutusest võib abifailide kaasa lisamise kord ja vajadus erineda.
Igal asutusel võib olla kasutusel erinev tööde tellimise kord. Soovitame luua asutusesiseselt enda vajadusele sobiva tellimise süsteemi. 

[END]

[START]

## Juurdepääsupiiranguga teave

Tellimuse loomisel peab määrama, kas tellimus sisaldab juurdepääsupiiranguga teavet („Tundlik: Jah/Ei“).
* **„Ei“** – kinnitad, et lähtefailides ja abimaterjalides ei ole isikuandmeid ega muud juurdepääsupiiranguga teavet.
* **„Jah“** – kinnitad, et lähtefailid või abimaterjalid sisaldavad isikuandmeid (sh eriliiki isikuandmeid) või muud juurdepääsupiiranguga teavet.
Kui sa pole kindel, vali pigem „Jah“.

**Mis on juurdepääsupiiranguga teave?**  
* Isikuandmed – nimi koos isikukoodi, sünniaja, aadressi, telefoninumbri või meiliaadressiga, pangakonto number, isikut tõendava dokumendi andmed.
* Eriliiki isikuandmed – andmed tervise, puude, rahvusliku või etnilise päritolu, usuliste või poliitiliste veendumuste, ametiühingusse kuulumise, seksuaalelu ja süüteoasjade kohta, samuti geneetilised ja biomeetrilised andmed.
* Asutusesiseseks kasutamiseks mõeldud teave (AK-märkega dokumendid).
* Muu teave, mille avalikustamine on piiratud (nt ärisaladus, menetlusandmed jms).

**Mida valik mõjutab?**  
Kui tellimus sisaldab juurdepääsupiiranguga teavet:
* ei saa avalikku tõlkemälu märkida kirjuta-mäluks, st selle tellimuse tõlkeid ei saa salvestada avalikku tõlkemällu;
* tõlkemällu salvestatud segmendid, mis tulevad sellest tellimusest, kustutatakse automaatselt 6 kuud pärast tellimuse vastuvõtmist või tühistamist.

**Kes saab valikut muuta?**  
Tellimuse tundlikkus määratakse tellimuse loomise hetkel. Tõlkekorraldaja saab hiljem tellimuse tundlikkust tõsta, muutes mittetundliku tellimuse tundlikuks. Vastupidi muuta ei saa. Ja kui tellimuse küljes olev avalik tõlkemälu on tundlikkuse muutmise hetkel märgitud kirjuta-mäluks, siis eemaldab süsteem selle sätte mälu küljest automaatselt.

Vt lisainfot ka peatükist „Andmete säilitamine ja kustutamine“.


[END]

[START]

## Alamtellimused

Alamtellimuste lehel kuvatakse kõiki sisseloginud kasutajaga seotud tellimuste alamtellimusi.
Kui kasutajale on antud juurdepääs, et näha ka asutuse teisi alamtellimusi, siis saab eemaldada linnukese valikust „Soovin näha vaid oma tellimusi“ ja kuvatakse kõiki alamtellimusi.
Lisaks saab alamtellimusi filtreerida ID, viitenumbri, keelesuuna, tüübi, siltide, staatuse, maksumuse, tähtaja, loomisaja, algusaja ja tellija järgi.

[BREAK]

**Alamtellimuste staatused**  
- Uus – tellija loodud uus tellimus  
- Registreeritud – tõlkekorraldajale töösse registreeritud tellimus  
- Teostajale edastatud (ülesanne) – alamtellimuse ülesanne on saadetud teostajale ootel ülesannete alla 
- Teostamisel (ülesanne) – alamtellimuse ülesanne on saadetud teostajale ja see on tema poolt töösse võetud  
- Teostatud (ülesanne) – alamtellimuse ülesanne on teostaja poolt lõpetatuks märgitud  
- Teostatud – kõik alamtellimuse ülesanded on lõpetatuks märgitud  
- Tühistatud – tellija või tõlkekorraldaja poolt tühistatud tellimus  
- Tellijale edastatud – tellijale saadetud valmis tellimus  
- Tagasi lükatud – tellija poolt tagasi lükatud valmis tellimus  
- Parandatud – tellijale uuesti saadetud muudatustega valmis tellimus  
- Vastu võetud – tellija poolt vastu võetud valmis tellimus

[END]

[START]

## Minu ülesanded

Minu ülesannete lehel kuvatakse sisseloginud kasutajale kõiki temaga seotud ülesandeid. Võimalik on vaadata aktiivseid ja ootel ülesandeid ning teostatud ülesannete ajalugu. Lisaks saab ülesandeid filtreerida ID, viite, keelesuuna, maksumuse, tüübi, siltide, tähtaja, loomisaja, algusaja ja tellija järgi.

[END]

[START]

## Päringud

Päringuid kuvatakse väliste teostajate kasutajatele, kellele on tema asutuse sätetest lisatud privileegid „Päringute vaatamine“ ja „Päringutele vastamine“. Väline teostaja saab lehel „Päringud“ hallata kõiki tema asutusele saadetud päringuid.  

Päringuid saab filtreerida staatuse järgi (ootel, aktsepteeritud, vastatud, keeldutud, pakkumus tagasi lükatud ja aegunud) ja otsida ülesande ID, tellija, töö tüübi, keelesuuna või päringule vastamise tähtaja järgi.  

Päringule klõpsates avaneb selle detailvaade, kus on näha tellija kontaktandmed, erijuhised, tellimuse andmed (tellimuse tüüp, valdkond, tellimuse tähtaeg, keelesuunad, maht, lähtefailid jms). Kasutaja saab detailvaatest päringule vastata: vajadusel sisestada hinna, lisada kommentaari ja päringu kas vastu võtta või sellest keelduda. Vastuse esitamisel saadetakse päringu saatnud tellijale selle kohta automaatne teavitus.  

[BREAK]  

Päringu avamisel kuvatakse päringu detailid kahes osas.  

**Päringu andmed**  
* Tellija nimi, asutus, meil ja telefoninumber  
* Päringule vastamise tähtaeg  
* Erijuhised päringu kohta  

**Tellimuse andmed**  
* Tellimuse ID ja tüüp
* Valdkond
* Tähtaeg (suulise tõlke puhul kuvatakse ka algusaeg, kestus ning tellimuse viis: kaugtõlge/kontakttõlge koos aadressi või lingiga)
* Erijuhised tellimuse kohta
* Lähtekeel ja sihtkeel
* Lähtefailid (kui need on päringuga jagatud)
* Maht  

**Päringule vastamine**  

Päringule klõpsates avaneb selle detailvaade ja päringu allosas saab väljale „Hind“ sisestada kogumaksumuse (kui tellija seda küsib). Lisaks saab vabatekstiväljale lisada tellijale kommentaari. Seejärel saab väline teostaja teada anda, kas ta on valmis pakutava töö vastu võtma või keeldub.
* **„Keeldu“**: päringu staatuseks määratakse „Keeldutud“. Süsteem palub enne keeldumise kinnitamist lisada kommentaari. Pärast keeldumist ei saa väline teostaja päringut enam muuta ega sellele vastata ja jagatud failid pole enam kättesaadavad.
* **„Võta päring vastu“**: süsteem saadab tellijale vastava teavituse ning kasutajale kuvatakse teade „Päring on vastu võetud ja edastatud tellijale ülevaatamiseks“.  
* Kui teostaja ei jõua reageerimisaja jooksul vastata, määrab süsteem päringu staatuseks automaatselt **„Aegunud“** ja päring suletakse.
Keeldumise, vastuvõtmise ja aegumise kohta saadetakse tellijale automaatteade meili teel.  

[END]

[START]

## Tellimuse detailid

Tellimuse detailide all kuvatakse tellimuse üldandmeid, alamtellimuste andmeid ja tellimuse lähte-ja valmisfaile.
Pärast tellimuse loomist ei saa tellimuse detailandmetes muuta tellimuse tüüpi, lähtekeelt ja sihtkeelt. Pärast tellimuse loomist saab tellimuse detailandmete all teha muudatusi viitenumbri ja erijuhiste väljal ning muuta tellimuse valdkonda, tähtaega, silte ja failide loendit.
Tellimusega seotud alamtellimusi saab töösse saata tõlkekorraldaja (kasutaja, kellel on privileegid „Tõlketellimuse korraldamine“ ja „Päringute haldamine“).

[BREAK]

**Tellimuse detailide muutmine**

Tõlkekorraldaja rolliga (või privileegiga „Tõlketellimuse korraldamine“) kasutaja saab tellimust ja sellega seotud alamtellimust hallata.

**Tellimuse üldandmete muutmine**

Enne tellimuse töösse suunamist tuleks kontrollida tellimuse üldandmeid. Soovi korral saab tõlkekorraldaja tellimuse üldandmetes teha järgmisi muudatusi.
* Muuta tellijat.
* Muuta tõlkekorraldajat.
* Kustutada/lisada lähtefaile.
* Kustutada/lisada abifaile.
* Muuta mittetundlik tellimus tundlikuks. Vastupidi muuta ei saa.
* Muuta tellimuse tähtaega või algus- ja lõpuaega.
* Muuta tellimuse viitenumbrit (so kokkulepitud viis tellimusi nimetada/nummerdada).
* Lisada tellimusele asutusepõhiseid silte.
* Muuta tellimuse valdkonda.
Tellimuse üldandmetes valitud tellimuse tüüp määrab alamtellimuse all kasutatava töövoo (näiteks suulise ja kirjaliku teenuse töövood on erinevate eelseadistustega). Tellimuse tüüpi ja keeli ei saa muuta pärast tellimuse loomist. Kui tellimus on loodud vale tellimuse tüübi või keelesuunaga, siis tuleks tellimus tühistada ja luua uus tellimus korrektse tellimuse tüübi ja keeltega.

**Alamtellimuse haldamine ja üldandmete muutmine**

Alamtellimus(ed) luuakse tellimuse üldandmetes määratud tellimuse tüübi järgi ning üldandmetesse lisatud lähtekeele ja sihtkeel(t)ega. Sõltuvalt valitud teenuse tüübist saab tõlkekorraldaja alamtellimuse all teha järgmist.
* Määrata ja muuta alamtellimuse all olevate ülesannete tähtaegasid või algus-ja lõpuaegasid.
* Kustutada/lisada faile.
* Lisada teostajatele ülesannete alla erijuhiseid.
* CAT-liidestusega tellimuse tüübiga tööde puhul lisada alamtellimusele tõlkemälud, saata tõlgitav tekst tõlkimiseks tõlketööriista ja teha tõlkemahuanalüüsi.
* Lisada ülesannetele töömahtu ja töötasu (käsitsi või tõlkemahuanalüüsi järgi).
* Saata ülesandeid andmebaasidesse lisatud teostajatele. Majasisesed teostajad (tõlkijad, tõlgid ja toimetajad) avanevad nupust „Lisa andmebaasist“ ja välispartnerid (tõlkebürood, teised riigiasutused jms) nupust „Koosta päring“.
* Teostajate valmis tööfaile alla laadida, kontrollida ja tellijale suunata. Seda sammu saab ka vahele jätta: sõltuvalt tellimuse tüübi sätetest saadab süsteem teostajate valmisfailid otse tellijale. Tellimuse tüüp, mille nimes on „ülevaatus“ (nt „Tõlkimine, Ülevaatus“), on mõeldud selleks, et teostaja poolt süsteemi üles laaditud valmisfailid saaks tõlkekorraldaja enne tellijaga jagamist ise üle vaadata ja väljastuseelse kontrolli teha. Lisaks saab tõlkekorraldaja valida, milliseid faile tellijaga jagada. Selleks on loodud valmisfailide loendisse märkeruut „Tellijaga jagatud“, mis võimaldab vaid valitud valmis tööfaile tellijaga jagada.

**Päringu saatmine välistele teostajatele**  

Kui alamtellimuse ülesandele ei ole määratud ühtegi asutusesisest teostajat, saab tõlkekorraldaja saata ülesande kohta päringu välistele teostajatele (nt teistele avaliku sektori asutustele või tõlkebüroodele). Selleks tuleb navigeerida alamtellimuse ülesande lehele (nt „Tõlkimine“) ja klõpsata nupule **„Koosta päring“**, mis asub majasiseste teostajate lisamise nupu „Lisa andmebaasist“ kõrval.  

Nupp „Koosta päring“ on aktiivne vaid siis, kui ülesandele ei ole veel ühtegi asutusesisest teostajat määratud ja kasutajal on privileeg „Päringute haldamine“. Isegi kui soovitakse saata üks päring terve tellimuse (kõikide alamtellimuste ja nende ülesannete) kohta, tuleb siiski päringud koostada iga alamtellimuse ülesande all eraldi.  

**Päringu koostamise võimalused**  

* Päringu saatmise vorm avaneb nupust **„Koosta päring“**. Seejärel saab valida nimekirjast välised teostajad, kellele soovitakse päring saata. Nimekirjas kuvatakse kõik välised teostajad, kes on lisatud asutuse **väliste teostajate andmebaasi**. Valida saab ühe või mitu välist teostajat.
* Päringule saab määrata vastamise tähtaja (kuupäev ja kellaaeg). Kuupäeva valimine ei ole kohustuslik.
* Päringu saab saata **kõigile korraga või kaskaad-režiimis**.
* Kaskaadmeetodi kasutamiseks tuleb teostajad panna järjekorda. Eespool olevad teostajad saavad päringu esimesena.
* Kaskaad-režiimis saab määrata **reageerimisaja**: 15, 30, 60, 120, 180 või 240 minutit. Reageerimisaja loendus algab päringu väljasaatmisel ja peatub, kui üks teostajatest on päringu vastu võtnud. Kui päring lükatakse tagasi või päring aegub, saadetakse päring automaatselt järgmisele nimekirjas olevale teostajale.
* Väljale „Erijuhised päringu kohta“ saab lisada vabas vormis teksti, mida kuvatakse kõikidele teostajatele.
* Tellimuses sisalduvaid faile saab päringuga kaasa saata (st neid saab jagada päringu saanud väliste teostajatega). Vajadusel saab laadida päringu juurde ka täiendavaid faile (need võivad olla erinevad tellimuse failidest).
* Lisaks tuleb valida rippmenüüst „Vali hinnastamise mudel“, mille põhjal päringu maksumust kalkuleeritakse või küsitakse.
* Pärast hinnastamise mudeli valimist kuvatakse ülevaatlikku kokkuvõtet ja valitud väliste teostajate loetelu koos nende hinnakirjajärgsete hindadega (kui need on määratud/valitud). Kaskaad-režiimi puhul saab vajadusel teostajate järjekorda muuta.
* Kui kõik andmed on korrektsed, võib päringu nupust „Saada päring“ välja saata. Süsteem saadab päringu kohta teostajatele meilid ja päring avaldatakse väliste teostajate süsteemis jaotises „Päringud“.

**Päringul on kolm hinnastamise mudelit**  

* **„Teostajapõhine hinnastamine“**: hind arvutatakse valitud teostaja hinnakirja alusel (teostajate hinnakirju saab vaadata/redigeerida menüü „Välised teostajad“ kaudu). Kui sisestada ühik ja ühiku maksumus käsitsi, siis rakendub see vaid nendele välistele teostajatele, kellel vastava keelesuuna ja oskuse hind andmebaasis puudub; teiste teostajate hindu see ei muuda, sest nendele arvutatakse kogumaksumus automaatselt hinnakirja alusel (nt kui sisestada mahuks 1 lehekülg ja välise teostaja A hinnakirjas on lehekülje hind 15,00€ ja välise teostaja B hinnakirjas on lehekülje hind 18,00€, siis kalkuleerib süsteem välise teostaja A päringu alla hinnaks 15,00€ ja välise teostaja B päringu alla hinnaks 18,00€). Erand: kui ülesandele on maht lisatud tõlkemahuanalüüsi järgi, kuid välisel teostajal hinnakirjas vastav oskus ja keelesuund puudub, siis automaatset hinnaarvestust süsteem teha ei oska.
* **„Fikseeritud hind“**: tellija saab märkida tööle hinna. See hind kehtib kõikidele teostajatele, kellele päring saadetakse ja tühistab nendega kokku lepitud hinnakirjas oleva hinna (automaatset arvutust hinnakirja ühikuhinnaga ei toimu). Seda hinnastamise mudelit saab kasutada näiteks siis, kui hind on juba Tõlkeväravast väljaspool kokku lepitud või pakutava teenuse täpne maksumus on juba ette teada.
* **„Küsi hinda“**: teostajatega jagatakse vaid ülesande mahtu, millele teostaja saab  ise oma hinda pakkuda (nt päringu maht on märgitud 50 lehekülge ja päringu vastuses saab iga väline teostaja sisestada, kui suur on sellise töö tasu).  

**Mis olukorras milline hinnastamise mudel valida?**  
* Teostajapõhine hinnastamine arvutab maksumuse automaatselt teostaja hinnakirja alusel. Eelistada seda siis, kui kõikidel välistel teostajatel on hankelepinguga hinnakiri fikseeritud ja see on Tõlkeväravasse sisestatud.
* Fikseeritud hind lubab tellijal ise määrata tööle kindla kogusumma, millega seda pakutakse kõigile päringu saajatele. See tühistab teostajapõhise hinnaarvestuse ja sobib hästi, kui tellimuse eelarve on paigas või hind on juba eelnevalt (nt väljaspool Tõlkeväravat) kokku lepitud.
* Hinna küsimise puhul kuvatakse päringu saajatele vaid mahuarvestust ja nad saavad esitada tööle oma hinnapakkumise. See on ideaalne lahendus suuremate eritööde tellimiseks, minikonkursside tegemiseks, lepinguga reguleerimata teenuste/keelte ostmiseks ja ka pakkumiste võrdlemiseks.  


**Päringute jälgimine ja tellimuseks vormistamine**  

Saadetud päringut kuvatakse alamtellimuse ülesande lehel jaotises **„Päringud välistele teostajatele“**. Iga päringu detailvaates kuvatakse päringu saajad ja staatused. Kõiki päringu saajaid teavitatakse uuest päringust meili teel, et nad Tõlkeväravasse sisse logiksid ja vastaksid.  

**Päringu staatused**
* Ootel: päring on saadetud ja vastuse ootel
* Saatmise ootel: päring on saatmise ootel (nt kaskaad-režiimi puhul)
* Vastatud: teostaja on päringu vastu võtnud
* Keeldutud: teostaja on päringust keeldunud
* Aegunud: vastamise aeg on möödas ja päringule ei vastatud
* Tühistatud: tõlkekorraldaja on päringu tühistanud
* Aktsepteeritud: päring on tellimuseks vormistatud
* Pakkumus tagasi lükatud: pakkumus ei osutunud valituks  

Pärast päringule vastuste saamist saab päringu sobivale teostajale tellimuseks kinnitada nupust **„Vali võitja“**. Seejärel saab võitnud väline teostaja meiliteate, et tellimus on talle määratud. Teised teostajad saavad teate põhjendusega, miks nad valituks ei osutunud. Põhjenduse saab lisada vabatekstiväljale. Väli on eeltäidetud tekstiga „Konkureeriva partneri pakkumus osutus valituks“ ja seda saab muuta. 

Sellega on päringu etapp lõppenud ja **edasine tellimuse haldamine toimub tavapärase tellimuse korraldamise loogika järgi**. Ülesande jaotisesse „Teostajad“ ilmub info valitud teostaja kohta kohe pärast seda, kui väline teostaja (nt tõlkebüroo tõlkekorraldaja) on ülesandele teostaja (tõlkebüroo tõlgi, tõlkija või toimetaja) määranud. Tellija asutuse tõlkekorraldaja peab alamtellimuse ülesandeid jagama ka teostajatega: **ülesannete alla lisatud failide ja ülesande jagamine toimub nupust „Jaga alamtellimus“**. 
Vajutades nuppu „Jaga alamtellimus“, käivitatakse alamtellimuse töövoog ja tehakse alamtellimus Tõlkeväravas nähtavaks ka määratud teostajatele. Kui pole tehtud alamtellimuse jagamise sammu, siis **ei näe** teostajad Tõlkeväravas seda alamtellimuse ülesannet **endale määratud ootel ülesannete loetelus**. **Alamtellimuse staatus peab olema „Teostajale saadetud“** ja kui teostaja selle kättesaamist kinnitab, liigub töö edasi staatusesse **„Teostamisel“**. Kui seda ei tehta, ei saa teostaja ülesandega alustada.

**Tellimuse failide jagamine välise teostaja tõlkijaga/toimetajaga**  

Kui väline teostaja on päringu vastu võtnud ja tellija on talle tellimuse töösse kinnitanud (nupust „Vali võitja“), peab välise teostaja tõlkekorraldaja ülesandele määrama teostajad. Esmalt saab väline teostaja teavituse pealkirjaga „Tellimus määratud“ ja seejärel saab ta tellimuse enda Tõlkevärava keskkonnas avada ja määrata ülesandele oma asutusesisese teostaja nupust „Lisa andmebaasist“ (nt enda tõlkebüroo tõlkijate seast valida ja määrata sobiva vaba lingvisti). Tellija asutuse tõlkekorraldaja peab seepärast alamtellimuse ülesandeid jagama alati ka teostajatega: ülesannete alla lisatud **failide ja ülesande jagamine toimub vaid nupust „Jaga alamtellimus“**. Ainult tellija asutuse tõlkekorraldaja saab ülesande teostajale nähtavaks teha. 

**Oluline teada päringute tegemisel välistele partneritele**  
* Tellimusele pääseb ligi ainult see väline teostaja, kellele tellimus on määratud ja teised päringu saajad tellimust ei näe.
* Väline teostaja ei näe tellimuse juures ka teiste väliste teostajate nimekirja ega saa ise samale tellimusele päringuid koostada.
* Tellimuse ja alamtellimuse staatuse muutumise kohta saadab süsteem teate kõigile tellimuse küljes olevale tellijale ja tõlkekorraldajale.
* Kui tellija on tellimuse üle vaadanud ja vastu võtnud, siis ei saa väline teostaja enam tellimust ega sellega seotud faile muuta ega alla/üles laadida.

[END]

[START]

## Tellimuse tühistamine

Tellimust saab tühistada tellimuse vaates klõpsates nuppu „Tühista tellimus“. 
Kui tellimus on tühistamise hetkel juba teostamisel, siis võib tekkida vajadus pooliku töö eest teostaja(te)le tasuda. Tühistamisel tuleks märkida ka tühistamise põhjus ja klõpsata „Jah, tühista“. Tühistatud tellimus tähistatakse staatusega „Tühistatud“. Teade tühistamise kohta koos tühistamise põhjendusega saadetakse tõlkekorraldajale ja tellijale, kes on tellimuse all määratud tellijaks/tõlkekorraldajaks. Sama töö uuesti tellimiseks tuleb luua uus tellimus.

[END]
[START]

## Tellimuse vastuvõtmine (tellija)

Kui tellimus on valmis (st tellimuse staatus on „Edastatud“ ja alamtellimuse staatus on „Teostatud“), siis saab tellija selle kohta Tõlkeväravast teate pealkirjaga „Tellimus vastuvõtmiseks valmis“. Valmisfaili(d) saab alla laadida tellimusega seotud alamtellimuse all „Valmisfailid teostajatelt“ tulbast. Lisaks on vaja tellimus heaks kiita klõpsates nupule „Võta vastu“. Seejärel on tellimus lõplikult valmis ja sellega seotud alamtellimused ja ülesanded suletakse. Tellimus saab staatuse „Vastuvõetud“ ja alamtellimusele jääb staatus „Teostatud“.

Kui tellija soovib tellimuse tõlkekorraldajale/tõlkijale/toimetajale tagasi saata, siis saab tellimuse tagasi lükata klõpsates nupule „Lükka tagasi“. Seejärel tuleb valida alamtellimus(ed), mida soovitakse tagasi lükata. Hea oleks juurde lisada ka lühike tagasilükkamise põhjendus ja kirjeldus, mida on vaja teisiti teha. Juhul kui tellijal on kaasa panna alamtellimusega seotud tagasisidefail, siis saab ka selle juurde lisada.

Tellimuse tagasilükkamise teade saadetakse tõlkekorraldajale. Vajadusel võtab tõlkekorraldaja tellijaga eraldi ühendust. Kui tellimust on vastavalt tellija tagasisidele muudetud ja see on valmis, siis saadetakse tellijale uuesti teade pealkirjaga „Tellimus vastuvõtmiseks valmis“. Tellimus loetakse lõpetatuks ning sellega seotud alamtellimused ja ülesanded suletakse kui see vastu võetakse.

[END]

[START]

## Kalender

**Kalender**

Kalender on mõeldud suuliste tõlketööde tellimiseks ja asutuse suuliste tõlkide tööaja korraldamiseks. Kalendri moodul sobib asutusele, kus on palju suulist tõlketööd ja tellimuste ning tõlkide tööaja haldamine on ajamahukas.  

Kalendris saab vastavate privileegidega kasutaja teha järgmist.
* Tellija saab sisestada tellimusi ja vaadata endaga seotud tellimusi.
* Tõlkekorraldaja saab sisestada tellimusi, vaadata sisestatud tellimusi ja tellimusi korraldada.
* Teostaja saab tellimusi vastu võtta, vaadata endaga seotud tellimusi ning oma töökalendrit koos hõivatud ja vabade aegadega süsteemi importida.  
  
Kalendri mooduli seadistamine ei ole vajalik asutustes, kus suulist tõlketeenust ostetakse harva. Muud suulist tõlketeenust (nt järeltõlget ja sünkroontõlget) saab tellida tavalise tellimusvormi kaudu kalendriväliselt („Tellimused“ -> „Lisa tellimus“). 

Kalendri lehel on alamtellimuste staatustel järgmine tähendus:   
„Teostajale edastatud“ ülesande tööpäring on teostajale saadetud;   
„Teostamisel“ ülesanne on teostaja poolt vastuvõetud;   
„Teostatud“ ülesanne on teostatud ja töö on lõppenud.   

[BREAK]

**Kalendri seadistamine**  

Kalendri funktsionaalsuste kasutamiseks tuleb kalender seadistada vastavalt asutuse vajadustele. Kalendrit ei saa seadistamiseta kasutada.

* Kalendri sätete all tuleb määrata asutuses tellitavad suulise tõlketeenuse keeled („Asutuse sätted“ -> **„Kalendri sätted“** -> „Muuda“ -> „Kalendri keeled“). Asutuse kalendri jaoks seadistatud keeled on need keeled, mida kuvatakse kalendri põhivaates ja neid keeli saab tellida otse kalendrist. Keeli, mida ei ole lisatud kalendri peamiste keelte loetelusse, saab tellida kalendri menüüst „Veel“ > „Lisa Tellimus“. Tellimusvormil saab valida kõiki süsteemi keeli. Puuduva keele saab vajadusel lisada ka kalendri peamiste keelte alla.
* Teostajate andmebaasi lisatud teostajate kontode sätted tuleb seadistada selliselt, et nad saaksid lisaks tavalistele tellimustele ka kalendri kaudu suulise tõlke tellimusi. Kõik teostajad, kellele on määratud hinnakirjas **oskusena** suuline tõlge ja kalendri keeled, ilmuvad kalendri vaatesse ja neile saab kalendrist suulise tõlketellimuse töösse määrata. **Oluline märkus!** Teostaja, kellele on tema sätete alla sisestatud ka „Lepingupartneri ärinimi“, loetakse asutuse väliseks teostajaks ja teda **ei kuvata** kalendris. See andmeväli võimaldab eristada kahte tüüpi teostajat: majasisesed teostajad (väli „Lepingupartneri ärinimi“ on tühi) ja välised teostajad (väli „Lepingupartneri ärinimi“ on täidetud). Vt lisainfot kasutusjuhendi peatükist „Teostajate andmebaas“. 
* Kalendri broneerimissüsteemi täpse toimimise jaoks on äärmiselt oluline, et iga teostaja impordiks oma isikliku töökalendri Tõlkeväravasse („Minu roll“ -> „Minu andmed“ -> „Impordi kalender“). Kui kalender on imporditud, siis oskab süsteem arvestada aegadega, millal teostaja **pole kättesaadav**, ega paku talle tööd hõivatud aegadel. Kui kõik teostajad oma kalendrit pidevalt ajakohasena hoiavad, siis suudab Tõlkevärav leida kiirelt esimese vaba tõlgi ja aitab tõlkide tööaegu vajaduspõhiselt ümber korraldada.  
* Kui asutuses on vajadus korraldada **kiirtellimusi** ja tõlkidele kiirtöid määrata, siis tuleks teostajatele määrata ka **EMO tööajad**. Need tööajad tuleb määrata vaid nendele teostajale, kes pakuvad suulist kiirtõlget. Selleks, et kalendrisüsteem tuvastaks, kes teostajatest on valmis kiirtellimusi vastu võtma, peab teostajale määrama EMO tööajad (need on kuupäevad, mil ta on valmis kiirtõlkeid tegema). EMO tööaegadele ei määra süsteem tellimusi automaatselt, vaid neid tellimusi määrab tõlkekorraldaja käsitsi. EMO tööaegade funktsionaalsus on loodud selleks, et kalendriga saaks hallata olukordi, mil kõik vabad tööajad on kalendris broneeritud, kuid tellija vajab siiski kiirtõlget. Tõlkekorraldaja kalendri peavaates on EMO-teostajad kollasel taustal.  
  
**Kalendrist suulise tõlketöö tellimine**

* Tellimuse saab esitada lehelt „Kalender“, valides kalendris kuvatava võõrkeele ja vaba aja. 
* Kui kalendris ei ole ühtegi vaba aega, saab kasutaja otsida järgmist vaba aega otsinguribalt. 
* Kui kalendris ei kuvata sobivat vaba aega, siis saab kasutaja lisada tellimuse menüüst „Veel“ > „Lisa Tellimus“. Sellest vormist tellimuse lisamisel saab kasutaja valida endale sobiva aja käsitsi. Sellisel juhul tegeleb tõlgi otsimisega tõlkekorraldaja.
* Tellija näeb kõiki oma tellimusi kalendris. Lisainfo saamiseks klõpsata tellimusele ja seejärel kuvatakse tellimuse detailid. 

**Kalendritellimuste korraldamine**

* Tõlkekorraldajale kuvatakse kalendris keeled ja vastavate keelte tõlgid. 
* Tõlkekorraldaja saab muuta tellimuse detaile.
* Kõiki kalendri kaudu tellitud suulise tõlke tellimusi on võimalik vaadata ka tellimuste vaates („Tellimused“ -> „Suulise tõlke tellimused“).


[END]

[START]

## Teostajate andmebaas

Teostajate andmebaasis kuvatakse kõik asutuse kasutajad, kes on teostajate andmebaasi lisatud. Uute teostajate süsteemi lisamiseks või olemasolevate teostajate eemaldamiseks klõpsata menüüst „Teostajate andmebaas“ nupule „Lisa/eemalda teostajaid“.

Teostaja konto andmete vaates saab hallata temaga kokkulepitud hinnakirja ja tõlkemäluanalüüsipõhist soodustuse tabelit. Teostajale saab lisada ka silte ja  kommentaare. Teostaja ise enda kontole lisatud silte ja kommentaare ei näe. Need on mõeldud asutusesiseseks kasutamiseks (eelkõige tõlkekorraldajale). Lisaks saab teostaja andmete alt vaadata temaga seotud aktiivseid ülesandeid (nupust „Vaata teostaja teostamisel ülesandeid“). Kui asutus kasutab suuliste tõlketellimuste jaoks Tõlkevärava kalendrit, siis võib teostajale määrata ka „EMO tööajad“. Need on vajalikud tõlkekorraldajatele kiirtellimuste haldamiseks.

Tõlkevärava kasutajate kontod on seotud kasutaja isikukoodiga ja tema nimega. Teostajate andmebaasi lisatud kasutajatele on võimalik lisada ka „Lepingupartneri ärinimi“. Kui teenust osutab asutuseväline partner (nt FIE, OÜ, vms) ja mitte eraisik või põhikohaga töötaja, siis soovitame teostajale lisada ka ärinime või viite koostöövormile. Kui asutus ostab teenust tõlkebüroolt või muult keeleteenuse pakkujalt, kus töötab enam kui üks inimene, siis soovitame partneri lisada asutuseväliste teostajate andmebaasi („Välised teostajad“ -> „Lisa/eemalda välispartneri konto“). Nii saab asutuseväline teostaja (nt tõlkebüroo) oma tõlkekorraldajatele, tõlkijatele ja toimetajatele Tõlkeväravasse ise kontod luua ning tellimusi neile töösse määrata.

[BREAK]

**Teostaja hinnakirja seadistamine**  
Teostaja oskuste ja hindade sisestamiseks tuleb avada tema üldandmete vaade ja menüüst „Hinnakiri“ klõpsata nupule „+ lisa keelesuund“.
1. Esmalt tuleb valida keelepaar, millele soovitakse oskust(teenust) lisada. Valida saab ühe lähtekeele ja ühe või mitu sihtkeelt. Valides rohkem kui ühe sihtkeele, tuleb arvestada, et valitud keeltele saab sisestada ühed ja samad hinnad. Kui soovid igale keelepaarile sisestada erinevad ühikuhinnad, siis tuleb iga keelepaar sisestada eraldi.
2. Järgmiseks saab valitud keelepaarile määrata oskused.
3. Viimaseks saab oskustele määrata ühikupõhised tasud. Juhul, kui mõnda arvestusühikut selle teostaja puhul ei kasutata või puudub kokkulepitud hind, siis võib jätta selle ühiku hinnaks nulli. See ei mõjuta süsteemi kasutamist. 


**Analüüsipõhine soodustus**  
Peamine arvestusühik ja tasuarvestuse kord võib asutustes erineda. Kui teie asutus soovib kirjalike tõlketellimuste jaoks kasutada tõlketööriista (sh kasutada tõlkemälusid ja tõlkemahuanalüüsipõhist soodustust), siis soovitame kõikide teostajatega kokku leppida sõnapõhine ühikuarvestus. Tõlkevärava tõlkemälupõhine tõlkemahuanalüüs ei kalkuleeri ega kuva lähteteksti(de) mahtu tähemärgi- ja leheküljepõhiselt. Tõlkemäluanalüüs arvutab teksti mahtu ja tõlkemälukattuvusi sõnades.

Tõlkemälu kasutamisest ja selle põhjal hinnasoodustuse arvutamisest saab juurde lugeda Tõlkevärava artiklist „Tõlketööde hankimise parimad praktikad ning põhimõtted“: https://github.com/keeleinstituut/tv-wiki/wiki/T%C3%B5lket%C3%B6%C3%B6de-hankimise-parimad-praktikad-ning-p%C3%B5him%C3%B5tted#t%C3%B5lkimisest-%C3%BCldiselt  

**EMO tööajad**  
Need tööajad võib teostajale määrata ainult siis, kui teostaja pakub suulist kiirtõlget ja asutus kasutab tellimuste haldamiseks Tõlkevärava kalendrit. Selleks, et kalendrisüsteem tuvastaks, kes teostajatest on valmis kiirtellimusi vastu võtma, peab esmalt teostajale määrama EMO tööajad (need on kuupäevad, mil ta on valmis kiirtöödeks). EMO tööaegadele ei määra süsteem tellimusi automaatselt, vaid neid tellimusi määrab tõlkekorraldaja käsitsi. Vt lisainfot kasutusjuhendi peatükist „Kalender“.

[END]

[START]

## Väliste teostajate andmebaas

Väliste teostajate andmebaasis kuvatakse kõik **asutusevälised teostajad**, kelleks võivad olla teised Tõlkeväravat kasutavad avaliku sektori asutused, erasektoris tegutsevad tõlkebürood või muud keeleteenuse pakkujad.  

Uue välispartneri lisamiseks või eemaldamiseks klõpsata nupule **„Lisa/eemalda välispartnerid“**. Linnuta välispartner, keda soovid lisada ja klõpsa „Kinnita“. Kui otsitavat välispartnerit nimekirjast ei leia, siis ei ole see asutus veel Tõlkevärava kontot taotlenud.  

[BREAK]

**Välise teostaja hinnakirja seadistamine**  

Välise teostajaga kokku lepitud hinnakirja lisamiseks/muutmiseks klõpsata „Vaata“, et seadistada keelesuunad, oskused, ühikud ja hinnad ning analüüsipõhine soodustus, kui see on ette nähtud (nagu asutusesisese teostaja hinnakirja koostamine (vt juhendit „Teostajate andmebaas“ > „Teostaja hinnakirja seadistamine“)). Sisestatud hindu kasutatakse päringu koostamisel automaatseks hinna kalkuleerimiseks siis, kui hinnastamise mudeliks valitakse „Teostajapõhine hinnastamine“.  

Kui teostajal hinnakirjas mingile teenusele ühikuhinda ei ole lisatud, saab päringu koostamisel valida hinnastamise mudeli „Fikseeritud hind“ (ühekordse kokkuleppehinna saamiseks) või „Küsi hinda“ (teostaja peab hinna ise pakkuma).  

**Väliste teostajate andmebaasi kasutamine**  

Väliste teostajate andmebaasi kasutavad enamasti tõlkekorraldajad (kasutaja privileegiga „Tõlketellimuse korraldamine“ ja „Päringute haldamine“) **päringute koostamiseks**: alamtellimuste all saab väliste teostajate nimekirjast valida ühe või mitu asutust, kellele soovitakse ülesande kohta päring saata. Andmebaasi lisatud teostaja andmed (sh neile loodud hinnakiri) kanduvad automaatselt üle päringu koostamise vaatesse ja ühikuhinnad ei vaja iga päringu puhul uuesti sisestamist. Päringu saatmiseks navigeerida alamtellimuse ülesande lehele (nt „Tõlkimine“ vm) ja klõpsata nupule „Koosta päring“, mis on teostaja lisamise nupu „Lisa andmebaasist“ kõrval.  

[END]

[START]

## Koondhinnakiri
Koondhinnakirja vaates saab filtreerida teostajaid keelte ja oskuste järgi, otsida teostajaid nime järgi ning sortida neid ühikuhinna järgi.

[END]

[START]

## Ülesanded
Ülesannete lehel kuvatakse kõiki sisseloginud kasutajaga seotud aktiivseid ülesandeid.

[END]

[START]

## Tõlkemälud

Tõlkemälude nimekirjas kuvatakse kõiki asutuse siseseid, asutustega jagatud ja avalikke tõlkemälusid. Tõlkemälusid saab filtreerida järgmiste parameetrite järgi: nimetus, sildid, valdkond ja keelesuund.

Tõlkevärava tõlkemälud on kolme erineva kasutuspiiranguga:  
* **„Asutuse sisene“** – tõlkemälu on jagatud ainult asutuse kasutajatega, kelle roll lubab mälusid vaadata, hallata ja/või kasutada;
* **„Asutustega jagamiseks“** – tõlkemälu on jagatud ka teiste avaliku sektori asutuste kasutajatega, kelle roll lubab mälusid vaadata, hallata ja/või kasutada;
* **„Avalik“** – tõlkemälu on jagatud kõikide Tõlkevärava kasutajatega.  

**Tõlkemälu haldamine**  

Tõlkemälu saab redigeerida tõlkemälu omav asutus. Kui asutus ei soovi tõlkemälu teiste asutustega jagada või see sisaldab AK-märkega tekste, siis tuleb määrata kasutuspiiranguks „Asutuse sisene“. Tõlkemälu andmete vaatamiseks ja haldamiseks tuleb klõpsata tõlkemälu nimetusele. Privileegiga **Asutuse tõlkemälu andmete muutmine** kasutaja saab muuta tõlkemälu nime, silte, kasutust, valdkonda, kommentaare ja tõlkemällu salvestatud segmente. 

**Tõlkemällu saab salvestada tõlkeid kahel järgmisel moel**  
* Tõlkemällu saab importida **väljaspool Tõlkeväravat koostatud tõlkemälu**. Selleks tuleb avada tõlkemälu või luua uus tõlkemälu ja tõlkemälu .tmx-fail sellesse importida (nupust „Impordi .tmx“). 
* Lisades tõlkemälu alamtellimusele kirjuta-mäluna, salvestatakse kõik selle **alamtellimuse tõlked valitud tõlkemällu** automaatselt. Kui tellimus sisaldab juurdepääsupiiranguga teavet (st on märgitud tundlikuks), ei saa avalikku tõlkemälu kirjuta-mäluks valida.  

**Tõlkemälu üldandmete** lehel kuvatakse konkreetse tõlkemäluga seotud alamtellimused. Kasutaja saab vaadata, milliste tellimuse tõlked on sellesse tõlkemällu salvestatud. See info aitab teha otsuseid, mis tüüpi tõlketellimustele saab seda tõlkemälu edaspidi kirjuta-mäluna lisada.

Asutuse tõlkemälusse salvestatud tõlkesegmentides saab muudatusi teha kasutaja, kellel on privileeg **„Asutuse tõlkemälu andmete muutmine“**. See võib olla vajalik siis, kui tõlkemälus on vaja teha parandusi või uuendada aegunud terminoloogiat/sõnastust. Tõlkemälu redaktor tõlgetest otsingu tegemiseks ja tõlgete muutmiseks avaneb nupust **„Ava tõlkemälu“**. 

**Segmentide automaatne kustutamine**  
Juurdepääsupiiranguga (st tundlikest) tellimustest tõlkemällu salvestatud segmendid kustutatakse automaatselt 6 kuud pärast tellimuse vastuvõtmist või tühistamist. Seetõttu võib tõlkemälu segmentide arv aja jooksul väheneda. Vt ka peatükki „Andmete säilitamine ja kustutamine“. 

[BREAK]  

**Tõlkemälude eksportimine**  
 
Tõlkemälusid saab alla laadida ühekaupa või hulgi. Tõlkemälud laaditakse alla **.tmx-failina**.
* Ükshaaval eksportimist saab teha tõlkemälu detailvaates: avada soovitud mälu ja vajutada nupule „Ekspordi“.
* Hulgi eksportimine on võimalik tõlkemälude koondvaates. Alla saab laadida ühe kindla keelesuuna koondmälu. Eksportimiseks on vajalik keelesuuna filtris valida ainult üks keelesuund (nt „et_en“). Eksportimisel luuakse kõikidest valitud tõlkemäludest üks koondmälu ja see salvestatakse kasutaja arvutisse. **NB!** Süsteem hoiatab kasutajat, kui eksportimiseks on valitud ka mitte-avalikud tõlkemälud. Kasutaja peab kontrollima, et ta tundlikuid andmeid kogemata alla ei laadiks.

**Märkus.** Avaliku ja jagatud kasutuspiiranguga tõlkemälu andmeid kuvatakse kõikidele Tõlkevärava kasutajatele, kelle roll lubab mälusid vaadata, hallata ja/või kasutada. St kasutajatele kuvatakse mälu ID, nimi, valdkond, keelesuund, segmentide arv, loomise aeg ja kommentaar.

**Tõlkemälu segmentide redigeerimine redaktoris**  

Tõlkemälu detailvaates saab privileegiga **„Asutuse tõlkemälu andmete muutmine“** kasutaja klõpsata nuppu **„Ava tõlkemälu“**, mis avab redaktori tõlkemälusse salvestatud tõlgete vaatamiseks ja redigeerimiseks. Avada ja redigeerida saab tõlkemälusid, mis kuuluvad kasutaja asutusele. Teiste asutuste avalikke või jagatud tõlkemälusid avada ja redigeerida ei saa.

Redaktor kuvab tõlkemällu salvestatud tõlkesegmendid kahes veerus: lähtekeel vasakul ja sihtkeel paremal (sarnaselt CAT-tööriistaga). Lehe ülaosas on otsinguväljad, kust saab otsida nii lähte- kui sihtkeele teksti sõnade, fraaside või lausete järgi.  Kui otsingule tulemusi ei leita, ei kuvata kasutajale ühtegi segmenti. Lehe alumises osas kuvatakse alati segmentide arv, mida parasjagu kasutajale välja kuvatakse või filtreeritakse.

* Segmendile klõpsates kuvatakse selle **lisainfo**: tõlkeühiku unikaalne ID tõlkemälus; lähteteksti ja sihtteksti tähemärkide arv; tõlkele eelnenud ja järgnenud segment konteksti andmiseks; tõlkeühiku loomise aeg ja tõlkeühiku viimane uuendamise aeg.
* Redaktoris saab kasutada ka **vormistamise kiirnuppe** (paks, kursiiv, allakriipsutus, ülaindeks ja alaindeks), et teha tõlgetes vormistuslikke muudatusi.
* **Ühe segmendi muutmine**: sihtsegmendile klõpsates saab tõlkes teha soovitud muudatused ja kõik tehtud muudatused salvestuvad automaatselt. 
* Segmendi kustutamine käib prügikasti ikooniga nupust.
* Tõlkemälu redaktoris avamise tegevus logitakse kasutajapõhiselt.

**Massmuudatused ja funktsioon „Leia ja asenda“**  
Sihtkeele otsinguriba paremas osas on noolekesega ikoon, mille alt avaneb asendamise funktsioon. Esmalt tuleb tippida reale „Filtreeri sihttekstist“ otsitav tekst ja seejärel tippida reale „Asenda tekstiga" uus tekst, millega soovitakse tõlget üle kirjutada. Leitud vastete asendamiseks on kaks valikut: „Asenda“ või „Asenda kõik“. Asendus rakendub ainult tekstiosale, mis on otsingu tulemusel leitud. Kõik tehtud muudatused salvestuvad automaatselt. 

**Samaaegne TMi redigeerimine redaktoris**: kui üks kasutaja on tõlkemälu redigeerimist alustanud, siis lukustatakse see teiste kasutajate jaoks. Teised kasutajad ei saa samal ajal seda tõlkemälu redaktoris avada.  


**Pane veelkord tähele!**  
Tõlkemälu saab hallata ja muuta vaid **tõlkemälu omav asutus**. Kui tõlkemälu omanik on teine asutus, siis seda muuta ei saa ja sellesse tõlkesegmente salvestada ei saa. Asutusega jagatud tõlkemälu saab vaid vaadata tõlkemälude nimekirjas ja seda saab lisada oma asutuse tõlketellimustele, et tõlkijad saaksid sealt tõlkevasteid kasutada.  

Tõlkemälude kasutamisest saab juurde lugeda Tõlkevärava Wiki artiklist **„Tõlketööde hankimise parimad praktikad ning põhimõtted“**: https://github.com/keeleinstituut/tv-wiki/wiki/T%C3%B5lket%C3%B6%C3%B6de-hankimise-parimad-praktikad-ning-p%C3%B5him%C3%B5tted  


[END]

[START]

## Tõlketööriista mahuanalüüs

Tõlketööriistas saab lähteteksti **mahtu sõnapõhiselt analüüsida**. Analüüsitakse lähteteksti tekstisisest kattuvust ja ka kattuvusi tõlkemäludega. Analüüsi põhjal saab tõlkimise tasu arvestada ja hinnata tõlkimiseks planeeritavat töökiirust.

**Mahuanalüüs**  
Sõnade, fraaside ja lausete eest, mille vasted on osalise kattuvusega võimaldab tõlke-eelarve pealt kokku hoida. Tõlkemälu kasutamisel võiks hinnasoodustuse arvutamisel kasutada järgnevat mudelit. Selle analüüsipõhise soodustuse saab seadistada iga teostaja all eraldi.

**Näidis analüüsipõhisest soodustusest**  
Korduvad vasted ja täielikud (101%) vasted: tasu täishinnast 25%  
100% kattuvad vasted: tasu täishinnast 25%  
95%-99% kattuvad vasted: tasu täishinnast 50%  
85%-94% kattuvad vasted: tasu täishinnast 50%  
75%-84% kattuvad vasted: tasu täishinnast 75%  
50%-74% kattuvad vasted: tasu täishinnast 100%  
0-49% kattuvad vasted: tasu täishinnast 100%  

101% ja 100% kattuvad vasted peaksid olema tasustatud, sest tõlkija peab need siiski üle kontrollima ja tõlkesse lisama. Tõlkemällu võib kõigest hoolimata vigu jääda ja terminoloogia võib aja jooksul muutuda. Sama sõna, fraas või lause võib nõuda sõltuvalt kontekstist eri kohtades erinevat tõlget. Kui tellija ei soovi 100% kattuvate vastetega teksti eest maksta, ei vastuta tõlkija 100% kattuvate vastetega tõlke õigsuse eest.

**Tõlkimiskiirus**  
Keskmine tõlkimiskiirus on umbes 200 kuni 300 sõna tunnis ja 1500 kuni 2500 sõna päevas. Täpne päevane tõlkemaht sõltub teksti olemusest ja keerukusest ning sellest kas tõlkimisel saab lisaks tõlkemälule kasutada ka masintõlget. Keskmine tõlkimiskiirus masintõlke kasutamise puhul on umbes 400 kuni 700 sõna tunnis ja 5000 sõna päevas.

[END]

[START]

## Tõlkemälu loomine 

Tõlkemälu tuleks nimetada võimalikult täpselt. Hea mälu nimetus viitab tõlkemälu sisule. Soovi korral saab mälule määrata ka valdkonna ja sildi(d), siis on kasutajatel lihtsam mälude nimekirjas otsingut teha ja tellimustele õige sisuga mälud leida ja lisada. Oluline on tõlkemälule määrata ka kasutuspiirang:  
- „Asutuse sisene“ – tõlkemälu on jagatud asutuse kasutajatega, kelle roll lubab mälusid vaadata, hallata ja/või kasutada;  
- „Asutustega jagamiseks“ – tõlkemälu on jagatud ka teiste avaliku sektori asutuste kasutajatega, kelle roll lubab mälusid vaadata, hallata ja/või kasutada;  
- „Avalik“ – tõlkemälu on jagatud kõikide Tõlkevärava kasutajatega.
Kui puudub soov mälusid teiste asutustega või avalikkusega jagada, siis tuleb määrata tõlkemälu kasutuseks „Asutuste sisene“.

[BREAK]

Tõlkemällu saab importida olemasolevaid mälusid. Tõlkeväravasse importimiseks sobib .tmx faililaiendiga tõlkemälufail.

Tõlkemälusid saab hallata kasutaja, kelle rollile on lisatud järgmised privileegid: „Asutuse tõlkemälude vaatamine“, „Asutuse tõlkemälu andmete muutmine“, „Asutuse tõlkemälu eemaldamine“, „Asutuse tõlkemälu import“, „Asutuse tõlkemälu eksport“ ja/või „Asutuse tühja tõlkemälu loomine“. 
Kasutajarollide privileege saab seadistada menüüst „Rollihaldus“.

[END]


[START]

## Tõlketööriist

Catto on Tõlkeväravasse sisseehitatud tõlketööriist (ka CAT-tööriist), millega tõlgitakse kirjalikke tõlketellimusi.

**Catto:**
* jagab tõlgitava faili segmentideks (enamasti lauseteks);
* pakub igale segmendile tõlkemäludest varasemaid tõlkeid või masintõlkevasteid;
* salvestab kinnitatud tõlked tõlkemällu, et neid saaks hiljem uuesti kasutada.

Lisaks saab Cattoga teha tõlkefailidele mahuanalüüsi ja eeltõlget. Mahuanalüüs näitab, kui suur osa tekstist on tõlkemäludes juba olemas, ja selle järgi saab arvutada töö mahu ja maksumuse. Eeltõlge täidab enne tõlkija tööd ära segmendid, mille kohta on tõlkemälus olemas täpne vaste.

Cattot saab kasutada ainult CAT-tellimustes. Kui tellija või tõlkekorraldaja sisestab uue tellimuse, peab ta tellimuse tüübiks (ostetavaks teenuseks) valima tellimuse tüübi, mille nimetuses on „(CAT)“, näiteks „Tõlkimine(CAT)“. Vaid nende tellimuse tüüpidega saab tõlkimisel kasutada Tõlkeväravasse sisseehitatud tõlketööriista.

[BREAK]

Alamtellimuse vaates on kolm vahekaarti:
* **üldinfo** – alamtellimuse tähtaeg, tellija lähtefailid ja teostajatelt saadud valmisfailid;
* **CAT-tööriist** – failide saatmine tõlketööriista, tõlkemälude valimine, mahu analüüsimine ja mäludega eeltõlkimine;
* **ülesande vahekaart** (nt „Tõlkimine(CAT)“) – teostajad, tähtaeg, maht ja hind.

### Failide ettevalmistamine tõlketööriista jaoks

Pärast tellimuse loomist saab tõlkekorraldaja või samaväärsete privileegidega kasutaja tellimuse lähtefailid tõlketööriista saata. Failide tõlketööriistas tõlkimiseks tuleb toimida järgmiselt:  
1) ava vahekaart „CAT-tööriist“;  
2) klõpsa alammenüüs „Failid“ nupule „Lisa failid“;  
3) märgi avanenud aknas linnukes(t)ega fail(id), mida soovid tõlketööriistas tõlkida;  
4) klõpsa nupule „Saada CAT-tööriista“, misjärel luuakse iga valitud faili kohta kakskeelne fail, mida saab tõlkida.

Kakskeelsed failid kuvatakse alammenüüs „Failid“ (veerud „Fail“, „Kinnitatud“ ja „Loodud“). Faili nimele klõpsates avaneb tõlketööriista redaktor uuel vahelehel.

Ühe lähtefaili kohta saab luua ühe aktiivse kakskeelse faili. Kui lähtefailid muutuvad või lähtefailide sisu muutub, tuleks eelmine kakskeelne fail kustutada ja luua uue lähtefaili põhjal uus kakskeelne fail. Pane tähele, et kakskeelse faili kustutamisel lähevad selle faili tõlked kaotsi ja neid ei salvestata süsteemi.

**Pane tähele!** Tõlketööriistas saab tõlkida vaid neid faile, mis on tõlkimiseks tehniliselt ette valmistatud ja mille tekst on redigeeritav. Nt piltidel olevat teksti ja skannitud PDF-faile tõlkida ei saa.

### Tõlkemälude kasutamine

CAT-tööriista alammenüüs „Tõlkemälud“ kuvatakse alamtellimusele valitud tõlkemälud. Iga mälu kohta kuvatakse ka selle keelesuund, nimetus ja selles olev tõlkesegmentide arv. Lisaks saab mälusid märkeruuduga märkida „Loe“- ja/või „Kirjuta“-mäluks.

**Tõlkeväravas olevate tõlkemälude lisamine tõlketellimusele**  
Klõpsa nupule „Lisa tõlkemälud“ ja seejärel avanenud aknas saab otsida süsteemist alamtellimusele sobivat tõlkemälu selle nime järgi ning lisaks saab filtreerida mälusid siltide ja valdkonna järgi. Värviline täpp tõlkemälu nime järel näitab tõlkemälu kasutust: oranž on asutusesisene, roheline on asutustega jagamiseks ja sinine on avalik. Märgi soovitud tõlkemälud linnukesega ja klõpsa nupule „Lisa“. Oluline on valida mälu, mille keelesuund ühtib alamtellimuse keelesuunaga. Alamtellimusele saab lisada kuni 10 tõlkemälu.

**Tõlkeväravasse uue tõlkemälu loomine**  
Alamtellimuse all saab luua ka täiesti uue tõlkemälu. Klõpsa nupule „Loo tühimälu“ ja täida väljad „Mälu nimi“ (vaikimisi alamtellimuse ID), „Valdkond“, „Lähtekeel“, „Sihtkeel“ ja „Kasutus“. Seejärel klõpsa nupule „Loo tõlkemälu“. Alamtellimuse all uut mälu luues ei saa mälu kasutuseks valida „Avalik“ või „Asutustega jagamiseks“. Seda saab määrata vaid tõlkemälude haldamise moodulis. Kui mälu kasutuseks on määratud „Avalik“ või „Asutustega jagamiseks“, jagatakse tõlkemälu ka asutuseväliste kasutajatega (nt teiste riigiasutustega).

**Tellimusele loe- ja kirjuta-mälu valimine**  
Alamtellimuse tõlkemälude loendisse lisatud tõlkemälu juures saab märkida, kuidas seda kasutatakse.
* **Loe** – tõlkemälust kuvatakse tõlkimise ajal tõlkevasteid ja seda kasutatakse mahuanalüüsis ja eeltõlkimisel.
* **Kirjuta** – tõlkemällu salvestatakse kõik selle alamtellimuse kakskeelses failis kinnitatud tõlked.

**Märkus.** Linnutamise valiku tegemisel salvestuvad need sätted kohe. Tõlkemälude lisamine, eemaldamine või ümbermärkimine ei käivita analüüsi ega eeltõlget automaatselt – pärast muudatust tuleks need uuesti käivitada.

**Soovitus.** Kui soovid mahukat või üldist asutuse tõlkemälu kasutada ainult tõlkevastete otsimiseks ja viitematerjaliks, siis märgi see ainult loe-mäluks. Sel juhul uusi tõlkeid alamtellimuse kakskeelsetest failidest sellesse ei salvestata. Korraga soovitame ühele alamtellimusele valida maksimaalselt kaks kirjuta-mälu (nt üks üldmälu ja teine tellimuse- või valdkonnapõhine mälu).

**Pane tähele!** Enne kui märgid tõlkemälu kirjuta-mäluks, veendu, et juurdepääsupiiranguga teave ei satuks tõlkemällu, kuhu see ei tohi sattuda.

**Juurdepääsupiiranguga tellimus.** Kui tellimus sisaldab juurdepääsupiiranguga teavet (st tellimus on märgitud tundlikuks), siis ei saa selle tellimuse tõlkeid avalikku tõlkemälu kirjutada. Küll aga võib tõlkeid salvestada tõlkemällu, mis on jagatud teiste asutustega. Kuid siis jagatakse tellimuse tõlkeid ka teiste asutustega. Tõlkekorraldaja peab ise otsustama, kas see on lubatud. Kui tõlkeid ei tohi asutusest välja minna, salvesta tellimuse tõlked ainult asutuse mälusse „Asutuse sisene“. Tundlikuks märgitud tellimuse tõlked kustutatakse tõlkemälust automaatselt 6 kuud pärast tellimuse vastuvõtmist või tühistamist (vt peatükki „Andmete säilitamine ja kustutamine“). Kui soovid konkreetse tellimuse tõlkeid kauem säilitada, siis tuleks need tõlked üle viia mõnda teise tõlkemällu anonüümitud kujul või muul viisil säilitada.


[BREAK]

### Mahuanalüüs

Mahuanalüüs näitab, kui suur osa tõlgitavast tekstist on tõlkemäludes juba olemas. Analüüsi tulemus on hinnapakkumise ja teostajate ülesannete all töömahu arvutamise alus. Mahuanalüüsi käivitamiseks:  
1) märgi alammenüüs „Failid“ linnukes(t)ega fail(id), mida soovid analüüsida (nupud „Analüüsi“, „Eeltõlgi“ ja „Laadi alla“ muutuvad aktiivseks alles pärast failide valimist);  
2) klõpsa nupule „Analüüsi“;  
3) avaneb aken „Analüüsi arvestus“, kus failid analüüsitakse ükshaaval ja kus kuvatakse ka kõikide failide koondanalüüs.

Analüüsimise ajal kuvatakse faili nime juures ootemärk. Mida mahukam on tõlgitav fail ja mida suurema segmentide arvuga on mälud, millega analüüsid, seda kauem võtab analüüsimine. Analüüsi aknas kuvatakse analüüsi käivitamise aeg, analüüsiks kasutatud tõlkemälude arv ja analüüsitud failide arv. Vahekaardil „Kõik“ on kõigi analüüsitud failide kokkuvõte, failinimedega vahekaartidel on iga faili mahuanalüüs eraldi. Analüüsi tabelis on vastete jaotus järgmine: kõik, kordused, 101%, 100%, 95–99%, 85–94%, 75–84%, 50–74% ja 0–49%. Iga vastetüübi kohta kuvatakse segmentide, lehekülgede, sõnade ja tähemärkide arv ning osakaal protsentides. Analüüsi saab alla laadida nupust „Laadi alla CSV“.

Kõik tehtud analüüsid jäävad alammenüüsse „Analüüsid“. Iga analüüsi kohta saab vaadata ka selle loomise aega, analüüsitud failide arvu, analüüsi staatust, analüüsitud sõnade koguarvu ja uute sõnade arvu (0–49% vasted). Analüüsi saab vaadata nupust „Vaata“ ja kustutada prügikastiikoonist.

**Märkus.** Analüüsi saab teha mitu korda. Nii saab enne hinnapakkumise tegemist võrrelda, milline tõlkemälude kombinatsioon annab kõige rohkem tõlkevasteid. Analüüsi võib teha igal ajal, ka pärast alamtellimuse teostajatele jagamist või isegi siis, kui töö on poolik või juba valmis.

### Eeltõlkimine tõlkemäludest

Eeltõlge täidab segmendid tõlkemälu vastetega enne, kui tõlkija tööd alustab. Eeltõlke käivitamiseks märgi alammenüü „Failid“ all eeltõlgitavad fail(id) ja klõpsa nupule „Eeltõlgi“.

Eeltõlge täidab kakskeelses failis kõik segmendid, millel on tõlkemälus 101% vaste (sama lause ja sama ümbritsev kontekst) ja 100% vaste. 101% vasted eeltõlkimine ka lukustab. See tähendab, et tõlkija ei pea nendega töötama ja nende eest tasu ei pea maksma. Ülejäänud segmendid jäävad tõlkijale tõlkimiseks ja kinnitamiseks.

Eeltõlge kirjutab üle ka juba kinnitatud segmendid ja seda saab käivitada ka pärast alamtellimuse teostajatele jagamist. Soovitame eeltõlke teha alati enne tõlketööga alustamist. Eeltõlkefunktsioon on vajalik tööriist tõlkekorraldajale, kes saab alamtellimuse tõlkimiseks ette valmistada ja selle abil töö eelarvet kontrollida.

### Töötamine tõlketööriista tekstiredaktoris

Vahekaardil „CAT-tööriist“ klõpsa alammenüü „Failid“ all „Ava redaktoris“. Tõlketööriista tekstiredaktor avaneb uuel vahelehel.

Redaktori päises kuvatakse alamtellimuse ID ja faili nimi. Selle all on tööriistariba vormingu, otsingu, sortimise ja filtreerimise jaoks. Vasakul on segmentideks jaotatud lähtetekst ja selle kõrval sihtteksti väljad. Paremal on tööpaneel, kus kuvatakse tõlkevasted, konkordantsotsing, terminiotsing ja QA-kontroll. Lehe jaluses kuvatakse faili segmentide, sõnade ja tähemärkide arv. Lisaks kuvatakse ka aktiivse segmendi lähte- ja sihtteksti tähemärkide arv.

Klõpsa sihtsegmendile, et avada see tõlkimiseks. Paremal tööpaneelil kuvatakse aktiivse segmendi tõlkevasted. Kõikide tõlkesegmentide sirvimiseks saad lehel üles- ja allapoole kerida.

**Igal segmendil on järgmised olekuikoonid:**
* **ring** – tühi ring näitab, et segment ei ole kinnitatud; roheline linnuke näitab, et segment on kinnitatud ja tõlkemällu salvestatud; kaks rohelist linnukest näitavad, et segment on kinnitatud ka toimetaja poolt;
* **vasteprotsent** – sinine „101“ tähistab 101% mäluvastet, roheline „100“ 100% mäluvaste jne;
* **korduse ikoon** – kuvatakse korduvatel segmentidel (vt „Kordused“);
* **lukk** – lukk näitab, et segment on lukustatud, ja hall lukk, et segment on lukustamata.

### Segmendi kinnitamine

Kui oled sisestanud oma tõlke, redigeerinud mälust lisatud tõlkevastet või muutnud eelnevalt tõlgitud segmenti, **peab segmendi kinnitama**. Segmendi kinnitamiseks klõpsa segmendi real tühjale ringile või kasuta kiirklahvi. Ring muutub roheliseks linnukeseks ja tõlge salvestatakse kirjuta-mällu. Pane tähele, et tõlkemällu kirjutatakse ainult kinnitatud tõlge. Kui muudad juba kinnitatud segmenti, kinnita see uuesti.

### Lukustatud segmendid

101% vastega eeltõlgitud segmendid on lukustatud ja need on tähistatud lukuikooniga, et neid kogemata ei muudetaks. Lukustatud segmendi muutmiseks klõpsa lukuikoonile ja ava lukk. Segmendi saab ka ise lukustada, klõpsates lukuikoonile.

### Kiirklahvide otseteed

Tõlketööriistas on kasutusel järgmised kiirklahvid. Kiirklahvide loetelu saab avada ka otse tööriistas, kui klõpsata menüünupul ☰ (kolm kriipsu).

| Funktsionaalsus | Kiirklahv |
|---|---|
| **Segment** | |
| Kinnita tõlge ja liigu järgmise kinnitamata segmendi juurde | Ctrl+Enter |
| Tühista kinnitatud tõlge | Ctrl+Shift+Enter |
| Lukusta / ava lukustatud segment | Ctrl+L |
| Kopeeri lähtesegment sihtsegmenti | Ctrl+Shift+U / Ctrl+Insert |
| Kõikide segmentide valimine | Ctrl+Shift+A |
| **Liikumine** | |
| Liigu järgmisele segmendile (teksti lõpus) | ↓ |
| Liigu eelmisele segmendile (teksti alguses) | ↑ |
| Liigu esimesele segmendile | Ctrl+Home |
| Liigu viimasele segmendile | Ctrl+End |
| Liigu segmendile | Ctrl+G |
| **Tõlkevasted ja otsing** | |
| Mäludest ja sõnastikest otsing valitud tekstiosale | Ctrl+K |
| Eelmine tõlkevaste | Ctrl+↑ |
| Järgmine tõlkevaste | Ctrl+↓ |
| Kopeeri valitud tõlkevaste sihtkeelde | Ctrl+Space |
| Kopeeri 1.–9. tõlkevaste sihtkeelde | Ctrl+1…9 |
| **Muutmine** | |
| Tegevuse tagasivõtmine | Ctrl+Z |
| Tagasivõetud tegevuse tagasipööramine | Ctrl+Shift+Z |
| Lisa silt | F8 |
| Mõttekriips (–) | Alt+Num - |
| Pikk mõttekriips (—) | Ctrl+Alt+Num - |
| **Vormindus** | |
| Paks | Ctrl+B |
| Kursiiv | Ctrl+I |
| Allakriipsutatud | Ctrl+U |
| Alaindeks | Ctrl+- |
| Ülaindeks | Ctrl+Shift+- |
| **Tööriistad** | |
| Järgmine külgpaneel | Ctrl+Alt+→ |
| Eelmine külgpaneel | Ctrl+Alt+← |
| Käivita QA-kontroll | F9 |

### Kordused

Kui ühes failis on identsed ja korduvad segmendid, tähistab tõlketööriist need korduse ikooniga. Esimese esinemise korduse ikoon on oranž ja järgmistel hall. Korduva segmendi tõlge kantakse üle kõigile järgmistele kordustele. Kui mõni kordus vajab teistsugust tõlget, siis tuleks see märkida erandiks, klõpsates korduse ikoonile.

### Segmentide filtreerimine

Mõnel juhul võib olla tõlkimise ajal vajalik töötada vaid teatud tüüpi segmentidega. Redaktori tööriistariba vasakus servas on **filtri ikoon**, mis avab kolm valikute plokki: segmendi olek, eeltõlke allikas ja sortimine.

**Segmendi olek**
* **Tühi**: segmendid, millel ei ole tõlget.
* **Mitte tühi**: segmendid, millel on tõlge.
* **Esimene kordus**: korduvate segmentide esimesed esinemised.
* **Lukustatud**: lukustatud segmendid.
* **Lukustamata**: lukustamata segmendid.

**Eeltõlgitud allikast**
* **101%**: segmendid, kus on kontekstiga täpne vaste tõlkemälust.
* **100%**: segmendid, kus on täpne vaste tõlkemälust.
* **99%**: segmendid, kus on 99% vaste tõlkemälust.
* **Osaline vaste**: segmendid, kus tõlkemälu vaste on osaliselt kattuv.
* **Vaste puudub**: segmendid, millel tõlkemälust vastet ei ole.

**Sortimine**  
Segmente saab sortida järgmiselt: lähtetekst A kuni Z, lähtetekst Z kuni A, lühimad segmendid enne, pikimad segmendid enne, suurima tõlkemälu vastega enne ja väikseima tõlkemälu vastega enne.

Teksti järgi saab segmente filtreerida väljadel „Filtreeri lähtetekstist“ ja „Filtreeri sihttekstist“. Kõik filtrid saab eemaldada nupust „Tühjenda filter“.

### Otsi ja asenda

Tööriistariba valiku „Filtreeri sihttekstist“ paremas servas on ikoon, mis avab asendusrea. Kirjuta otsitav tekst väljale „Filtreeri sihttekstist“ ja asendustekst asendusväljale. Seejärel saab kasutada nuppe:
* **„Asenda“** – asendab ühe esinemise;
* **„Asenda kõik“** – asendab kõik esinemised failis;
* **‹ ja ›** – saab liikuda leitud esinemiste vahel.

Asendamine kinnitatud segmendis muudab segmendi kinnitamata olekusse ja see segment tuleb uuesti kinnitada.

### Tõlkemäluvasted

Kui klõpsata segmendile selle tõlkimiseks, siis kuvatakse paremal paneelil vahekaardil „CAT“ tõlkevasted kõikidest alamtellimusele lisatud loe- ja kirjuta-märkega tõlkemäludest. Iga vaste juures on lähtetekst, tõlkemälu vaste kattuvuse protsent ja tõlge. Kattuvuse protsent on 101% vaste puhul sinisel, 100% puhul rohelisel taustal, 99%–50% puhul oranžil taustal ja alla 50% puhul punasel taustal.

Klõpsa tõlkevastel üks kord, et näha vaste andmeid:
* **Tõlkevaste pakkuja** (nt TM – tõlkemälu, MT – masintõlge vms);
* **Nimi** – tõlkemälu nimetus;
* **Eelnev lähtekontekst ja järgnev lähtekontekst** – lähtesegmendile tõlkemälus eelnenud ja järgnenud tõlkesegment;
* **Loodud ja uuendatud** – selle kirje loomise ja viimase muutmise aeg.

Nende andmete abil saab hinnata, kui usaldusväärne ja ajakohane tõlkevaste on.

Tõlkevaste sisestamiseks sihtsegmenti tee sobival tõlkevastel topeltklõps. Seejärel saab tõlget muuta ja segmendi kinnitada.

### Konkordantsotsing

Konkordantsotsingu vahekaardi kaudu saab teha käsitsi otsingut tõlkemäludest. See võimaldab otsida konkreetset sõna, lauset, terminit, väljendit või fraasi alamtellimusele lisatud tõlkemälu(de)st.  
1) Klõpsa paremal paneelil vahekaardil teisele ikoonile, et avada „Konkordantsotsing“.  
2) Kirjuta väljale „Otsi…“ otsitav tekst ja vajuta klahvi „Enter“.  
3) Tulemustes kuvatakse lähtetekst, kattuvuse protsent ja tõlge. Klõpsa tulemusele, et näha tõlkemälu nimetust, erinevust otsitud tekstist (esile tõstetud), konteksti ning loomise ja uuendamise aega.

**Pane tähele**, et konkordantsotsing võrdleb otsitavat teksti kogu tõlkemälu segmendiga. Seetõttu ei pruugi üksik sõna pikas lauses tulemustesse jõuda. Soovitame otsida pigem mitmesõnalist fraasi. Kui vasteid ei kuvata, ei tähenda see tingimata, et otsitavat sõna tõlkemälus ei ole.

### Vormindus ja sildid

Sildid (ka tägid) on märgised, mis näitavad XLIFF-failis, kus tekstis on vorming või mõni objekt. Tõlketööriistades tähistatakse nendega teksti osi, mis erinevad ülejäänud tekstist, näiteks kirjatüübi, kirja suuruse või värvi poolest. Tõlkevärava tõlketööriist kasutab silte selleks, et tõlgitud faili paigutus ja vorming oleksid samad mis lähtefailil.

**Mida sildid näitavad**  
Segmendis tähistatakse siltidega näiteks: paksu kirja ja kursiivi, värvilist teksti ja värvilist tausta, linke, välju jms. Sildid näitavad, kus vorming algab ja lõpeb või kus asub mõni objekt.

**Mida tõlkija siltidega teeb**  
Paigutab sildid sihttekstis samade sõnade ümber või samasse kohta, kus need on lähtetekstis.

**Millal silte ei kuvata**  
Kui vorming kehtib tervele segmendile või mitmele segmendile korraga, silte ei kuvata. Vorming on failis alles ja jõuab tõlkesse automaatselt.


**Siltide liigid**
* **Paarissilt**: avav ja sulgev silt ümbritsevad vormindatud teksti (nt allajoonitud tekst);
* **Üksiksilt**: üks silt tähistab objekti või kohta tekstis (nt pilt, väli, peidetud tekst).

Üks silt võib sisaldada mitut vormingut korraga (nt paks, punane ja allajoonitud tekst).

**Siltide värvid**
* **Lilla silt** (`{1}`, `{2}` …) on lähtefailist tuvastatud vorming.
* **Sinine silt** (`{b}`, `{i}` …) on vorming, mille tõlkija lisas ise vormingunuppudega.

**Siltide lisamine**  
Sildid saab tõlkesse lisada nupuga „Lisa silt“ (F8). Soovitame neid mitte asendada vormingunuppudega B, I, U, S, x₂, x². Nii säilib algfaili vorming.
* Paarissildi lisamiseks märkida sihttekst, mille ümber silt tuleb ja klõpsata nupule „Lisa silt“.
* Üksiksildi lisamiseks viia kursor kohta, kuhu silt tuleb ja klõpsata nupule „Lisa silt“.

Sildid on nummerdatud: 1, 2, 3 jne. Kui lähtesegmendis on rohkem silte, siis saab need lisada järjest: kõigepealt esimene, teine jne.

**Vormingunupud**  
Nuppudega saab lisada vormingut, mida lähtetekstis ei ole. Märgi sihttekstis soovitud tekst, millele soovid vormingut lisada ja klõpsa vormingunupule.
* **B** – paks kiri;
* **I** – kursiiv;
* **U** – allajoonitud tekst;
* **S̶** – läbikriipsutatud tekst;
* **x₂** – alaindeks;
* **x²** – ülaindeks.

### Tõlke allalaadimine tõlketööriistast

Faile saab alla laadida alamtellimuse vahekaardi „CAT-tööriist“ alammenüüst „Failid“. Märgi linnukes(t)ega soovitud fail(id) ja klõpsa nupule „Laadi alla“. Avanevast menüüst saab teha kolm valikut:
* **Originaal** – lähtefail allalaadimiseks;
* **XLIFF** – kakskeelse tööfaili allalaadimiseks; see fail sisaldab nii lähteteksti kui ka sihtteksti ja seda faili saab avada ka teistes tõlketööriistades;
* **Tõlgitud** – tõlgitud fail samas vormingus nagu lähtefail (nt kui tõlkimisse saadeti DOCX-fail, siis laaditakse alla tõlgitud DOCX-fail jne).

**Enne valmis tõlke allalaadimist veendu, et kõik segmendid on tõlgitud ja kinnitatud.**

### Kvaliteedikontrollid

Tõlkele saab teha automaatseid kontrolle, et veenduda tõlgete kvaliteedis.

Catto QA-kontrollidel on määratletud reeglid, mis kontrollivad tõlkesegmente. Kontroll annab hoiatused, mis kuvatakse kasutajale QA-paneelis. QA-kontrolli tegemiseks tuleks valida „Käivita kõik kontrollid“. Süsteem automaatselt seda ei tee. QA-kontrolli saab käivitada mitu korda ja iga kord eri reeglite valikuga. Enne QA-kontrollide tegemist saab valida, milliseid reegleid soovitakse kontrollida. Kontrollitavate reeglite valiku teeb kasutaja, kes selles sammus faili avab ja sellega töötab.

**QA-kontrollidega töötamine**  
QA-paneeli kaudu saab QA-kontrollnimekirja seadistada (mida kontrollida/kontrollimata jätta), QA-d käivitada, märkida QA-hoiatusi ignoreerituks, hoiatusi vaadata ja nendele klõpsata.

Üksiku hoiatuse saab märkida eiratuks (sest see on valepositiivne). Hoiatuse ignoreerimisel saab valida „Eira kõiki seda tüüpi hoiatusi“, et ei peaks sama korduvat viga kogu faili ulatuses ükshaaval eiratuks märkima. Ignoreeritud leidude kuvamise saab sisse/välja lülitada (et vaadata vaid avatud või ignoreeritud hoiatusi).

**QA-kontrollide nimekiri**

| Kontroll | Mida see tuvastab |
|---|---|
| „Lõpukirjavahemärgid ei ühti“ | Tuvastab segmendid, kus sihtsegmendi lõpukirjavahemärk ei ühti lähtesegmendi omaga |
| „Topelttühikud“ | Tuvastab sihtsegmendis kaks või enam järjestikust tühikut |
| „Algus- või lõputühikud“ | Tuvastab segmendid, mille sihtsegmendis on algus- või lõputühikud, mida lähtesegmendis ei ole |
| „Numbrid erinevad“ | Tuvastab segmendid, mille sihtsegmendis on numbrid puudu, lisandunud või vales järjekorras või valel kujul võrreldes lähtesegmendiga |
| „Tühi segment“ | Tuvastab segmendid, mis on tühjad |
| „Kinnitamata segment“ | Tuvastab segmendid, mis pole kinnitatud |
| „Sihttekst on lähtetekstiga sama“ | Tuvastab segmendid, milles sihtsegment = lähtesegment |
| „Puuduvad, üleliigsed või korduvad sildid“ | Tuvastab segmendid, milles lähtesegmendis sisalduv vorming või silt ei ole sihtsegmendis säilinud |
| „Tühjad sildid“ | Tuvastab segmendid, milles avava ja sulgeva sildi vahele ei ole jäänud teksti/sümbolit, mis teeb vormingu üleliigseks või vigaseks |
| „Siltide järjekord“ | Tuvastab segmendid, mille sihtsegmendis on sildid vales järjekorras, teineteise sisse pandud või sulgemata võrreldes lähtesegmendiga |
| „Vorming, mida fail ei säilita“ | Tuvastab segmendid, milles sihtsegmendis oleva sildi sisu või atribuut erineb lähtesegmendi omast |
| „Sama lähtetekst, erinev tõlge“ | Tuvastab segmendid, kus identsed lähtesegmendid on erinevalt tõlgitud |
| „Erinev lähtetekst, sama tõlge“ | Tuvastab segmendid, kus erinevad lähtesegmendid on tõlgitud identselt |
| „Õigekiri“ | Tuvastab kirja- ja trükivead, võrreldes sõnu aktiivse sõnastikuga |

[BREAK]



[END]

[START]

## Tellimuste aruande eksport

Tellimuste andmete töötlemiseks saab need Tõlkeväravast välja eksportida. Määrata tellimuste periood ja soovikorral ka tellimuste staatus. Staatust ei pea valima. Kui jätta see valik tegemata, siis tellimuste aruandesse eksporditakse kõik valitud perioodi tellimused.

[BREAK]

Eksporditav fail on CSV-fail. Andmete eksportimine võib olla vajalik perioodikokkuvõtete koostamiseks, statistika tegemiseks jms.

[END]

[START]

## Keeletööriistad

Keeletööriistade lehel saab Tõlkevärava kasutaja masintõlkida teksti või faili tõlketellimust esitamata. Valida saab kahe keelemudeli vahel: **eTranslation** (Euroopa Komisjoni masintõlketeenus; kõigil asutustel on ühine litsents) ja **Azure OpenAI (Copilot)** (Microsofti suur keelemudel; asutusepõhine litsents). Copiloti kasutamiseks tuleb asutuse peakasutajal Azure OpenAI API võti Tõlkeväravasse ühendada „Asutuse sätted“ kaudu.

Keeletööriistade kasutamine
1. Valida **keelesuund**: lähtekeel vasakul ja sihtkeel paremal. Keelesuunda saab vahetada noolenupu abil.  
2. Valida **tööriist**: kas tavaline masintõlge (eTranslation) või suur keelemudel Azure OpenAI (Copilot).  
3. eTranslationi puhul määrata ka teksti **valdkond**. See aitab masinal leida täpsemaid termineid ja koostada korrektsema tõlke.  
4. Copiloti puhul tuleb valida sobiv **viip** ehk käsklus, mida keelemudel tekstiga tegema peab.  
5. Sisestada oma tekst väljale „Lähtetekst" (maksimaalselt 5000 tähemärki) või laadida üles fail (vahekaardilt **„Fail“**).  
6. Klõpsata nupule **„Alusta“** ja seejärel alustab valitud keelemudel teksti töötlemist.  

Tõlge ilmub paremale väljale „Sihttekst“. Masina koostatud teksti saab kopeerida lõikelauale klõpsates kopeerimisnupule „Sihttekst“ välja paremas ülanurgas.

Keeletööriistade kasutamiseks peab kasutaja rollile olema lisatud privileegid **„ETranslation masintõlke kasutamine“** ja **„OpenAI Azure masintõlke kasutamine“**. Privileegi puudumisel ei kuvata kasutajale menüüd „Keeletööriistad“. Privileege saab seadistada asutuse peakasutaja.

[BREAK]

**eTranslation – valdkonna valik**

eTranslation on Euroopa Komisjoni masintõlkemootor, mis on loodud ELi institutsioonide dokumentide tõlkimiseks. Masintõlkekvaliteet on kõrgem, kui valida tekstile vastav valdkond. Valdkonnad, mida masintõlkemootor oskab tõlkida on järgmised.

- **Üldine tekst** – tavapärane asjaajamistekst, mis ei kuulu ühtegi allpool loetletud valdkonda
- **ELi ametlik tekst** – ELi institutsioonide ametlikud dokumendid ja õigusaktid
- **Euroopa Keskpank** – rahandus- ja pangandusalane tekst
- **Intellektuaalomandi amet** – patendid, kaubamärgid ja autoriõigus
- **Kvaliteedihinnang** – hindamis- ja auditidokumendid
- **Euroopa Kohus** – kohtuotsused ja kohtumenetluse materjalid

Kui teksti sisu ei vasta ühelegi loetletud valdkonnale, siis tuleb valida „Üldine tekst“. Lisaks rõhutame, et kuigi masintõlketehnoloogia on aastate jooksul märkimisväärselt arenenud, võivad masintõlke kvaliteet ja täpsus sõltuvalt teksti valdkonnast ja keelepaarist varieeruda.

**Azure OpenAI (Copilot) – tõlkemalli valik**

Azure OpenAI (Copilot) suure keelemudeli kasutamisel saab valida nelja viiba vahel, mis on kohandatud tegema järgmist.

- **Tõlgi (standard)** – tavaline otsetõlge lähteteksti sisu muutmata
- **Tee kokkuvõte (tõlgi)** – loob lähteteksti põhjal kokkuvõtte sihtkeeles
- **Kasuta ametlikku stiili (tõlgi)** – tõlgib teksti ametliku asjaajamiskeele normidele vastavas stiilis
- **Paranda ja viimistle (toimetamine)** – parandab ja korrigeerib juba sihtkeeles kirjutatud teksti (st ei tõlgi lähtekeelest, vaid parendab sihtkeelset teksti)

**Failide tõlkimine**

Faili masintõlkimiseks valida vahekaart **„Fail“**. Laadida fail üles. Tõlkida saab järgmisi failivorminguid: .docx, .xlsx, .pdf, .txt. Üles laaditud fail kuvatakse jaotises „Lisatud fail“. Klõpsates nupule **„Alusta“** saadetakse fail masintõlkesse. Tõlkimise edenemist tähistab märge „Tõlkimine käib...“ paremal pool jaotises „Tõlgitud failid“. Kui tõlge on valmis, saab tõlgitud faili alla laadida.

Faili tõlkimise vaates on saadaval ka nupp **„Vormista tellimuseks“**. See võimaldab masintõlke tulemuse põhjal koostada ametliku tõlketellimuse. Näiteks kui soovitakse teksti täiendavalt toimetada professionaalse tõlkija poolt, sest masintõlkest ei piisanud. Tellimuseks vormistamisel kantakse fail üle tellimusvormile, kus kasutaja saab täiendada tellimuse andmeid ja esitada tavalise tellimuse.

[END]

[START]

## Sildid
Asutus saab võtta kasutusele enda vajaduste järgi kohandatud siltide süsteemi, mis aitab tõlkeid paremini korraldada. Siltide kategooriaid on viis: oskused, valdkonnad, teostajad, tõlkemälud ja tellimused.  

**Oskused**  
Need on seotud töövoogudega ning teostajate andmebaasi lisatud teostajate oskuste ja hinnakirjadega.  
**Valdkond**  
Need on seotud töövoogudega ja tõlkemäludega. Igal tellimusel ja tõlkemälul on küljes valdkonna silt.  
**Tellimus**  
Tellimustele saab lisada silte, mis aitavad tellimusi hallata ning siltide järgi tellimusi otsida ja filtreerida.  
**Teostaja**  
Teostajatele saab lisada silte, mis aitavad teostajate andmebaasist teostajaid siltide järgi otsida ja filtreerida.  
**Tõlkemälud**  
Tõlkemäludele saab lisada silte, mis aitavad tõlkemälusid hallata ning siltide järgi tõlkemälusid otsida ja filtreerida.  

[BREAK]

* **Oskuste** all on loetelu teenustest, mida teostajad osutavad. Oskusi saab teostajate andmebaasi lisatud kasutajatele nende andmete seadistamisel/muutmisel lisada. Oskuste põhjal saab teostajatele hinnakirju luua. Oskusi ei saa ise muuta, kustutada ega juurde lisada. Uute lisamiseks tuleb kirjutada Tõlkevärava klienditoele.
* **Valdkonna** siltide all on loetelu Tõlkevärava peamistest valdkondadest. Igat tellimust sisestades ja igat tõlkemälu luues tuleks sellele määrata valdkond. Need sildid aitavad eri sisuga tellimusi/mälusid eristada, filtreerida ja otsida. Valdkondi ei saa ise muuta, kustutada ega juurde lisada. Uute lisamiseks tuleb kirjutada Tõlkevärava klienditoele.
* **Tellimusega** seotud siltide funktsionaalsus lubab tellimustele lisada asutusepõhiseid märkeid. See võimaldab asutusel kasutusele võtta tellimuste haldamiseks endale sobiva tellimuste tähistamise süsteemi. 
* **Teostajatega** seotud siltide funktsionaalsus lubab teostaja andmebaasi lisatud kasutajatele lisada asutusepõhiseid märkeid. See võimaldab asutusel kasutusele võtta teostajate andmebaasi haldamiseks endale sobiva teostajate tähistamise süsteemi.  
* **Tõlkemäludega** seotud siltide funktsionaalsus lubab tõlkemäludele lisada asutuse põhiseid märkeid. See võimaldab asutusel kasutusele võtta tõlkemälude haldamiseks endale sobiva tõlkemälude tähistamise süsteemi.  
 

Silte saab hallata kasutaja, kelle rollile on lisatud järgmised privileegid: „Siltide lisamine“, „Siltide muutmine“ ja/või „Siltide eemaldamine“. Kasutajarollide privileege saab seadistada menüüst „Rollihaldus“.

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

**Kalendri sätted**  
Kalendris saab valida peamised tellitavad suulise tõlketeenuse keeled, mida kalendri peavaates kasutajatele kuvatakse. Asutus saab kalendri keelte loetelusse lisada kõik võõrkeeled, mida tellitakse. Keelesuunda kalendris valida ei saa. Süsteem lähtub sellest, et üks keeltest on alati eesti keel ja kasutaja valib võõrkeele, millest või millesse tõlgitakse.

[BREAK]

[END]

[START]

## Asutuse süsteemi sätted

Asutuse ülestes sätetes saab hallata tõlkeanalüüsipõhist soodustuste tabelit. Analüüsipõhise soodustuse protsendid võetakse üle vaikeväärtusena teostajate hinnakirjadesse. Kui asutuse analüüsipõhine soodustuse tabel on kinnitatud, siis võib selle alusel luua teostajatele hinnakirjad.

**Märkus.** Kui muuta asutuse üleseid soodustuse protsente pärast teostajate hinnakirjade loomist, siis see ei kirjuta tagasiulatuvalt teostajatele juba loodud hinnakirja soodustusprotsente üle.

[BREAK]

Võimalik on ka asutusepõhisest soodustustes teistsugust soodustuse süsteemi kokku leppida. Iga teostaja andmetes saab määrata kasutajale teistsugused protsendid (% hinnast = makstav tasu teostajaga kokkulepitud ühiku täishinnast). Lisaks saab üksikute tellimuste all kokkuleppel teostajatega makstavate tasude andmetes soodustuse protsente käsitsi muuta. Asutuse tõlkeanalüüsipõhine soodustuste tabel on vaikeväärtusena süsteemis kasutusel.  
Tõlkemälu kasutamisest ja selle pealt hinnasoodustuse arvutamise põhimõtetest saab rohkem lugeda Tõlkevärava Wikist: https://github.com/keeleinstituut/tv-wiki/wiki/T%C3%B5lket%C3%B6%C3%B6de-hankimise-parimad-praktikad-ning-p%C3%B5him%C3%B5tted#t%C3%B5lkimisest-%C3%BCldiselt 

[END]

[START]

## Auditlogid

Logide kuvamiseks ja .csv faili eksportimiseks tuleb määrata parameetrid, mille kohta andmeid otsitakse.  
Logidest saab vaadata järgmist:  
- kasutajate sisse- ja väljalogimine;  
- kasutajate lisamine/deaktiveerimine/arhiveerimine;  
- teostajate andmete muutmine;  
- tellimuste lisamine/muutmine/tühistamine;  
- rollide lisamine/muutmine/kustutamine;  
- süsteemiteadete saatmine;  
- failide lisamine/kustutamine/eksportimine.  

[BREAK]

Logisid säilitatakse 730 päeva.

[END]

[START]

## Andmete säilitamine ja kustutamine

Tõlkevärav kustutab teatud aja möödudes tellimused, failid, tõlkemälu segmendid ja kasutajate andmed automaatselt. Kustutamine on lõplik ja kustutatud andmeid ei saa taastada. Kustutamisest süsteem ette ei teavita.

Mida ja millal kustutatakse?
* Tellimuse failid (lähtefailid, abifailid, valmisfailid) kustutatakse 6 kuud pärast tellimuse vastuvõtmist või tühistamist. See kehtib kõikidele tellimustele, sõltumata sellest, kas tellimus sisaldab juurdepääsupiiranguga teavet. Tellimus ise jääb alles, kuid sellel pole enam faile. Kui valmis tõlget on vaja kauem säilitada, tuleb failid alla laadida ja mujal säilitada.
* Juurdepääsupiiranguga tellimusest kustutatakse tõlkemällu salvestatud segmendid 6 kuud pärast tellimuse vastuvõtmist või tühistamist. Kustutatakse need segmendid, mis tundlikuks märgitud tellimuse käigus tõlkemällu lisati. Tõlkemälusse muudest tellimustest salvestatud segmendid jäävad alles ja tõlkemälu ise jääb samuti alles. 
* Tõlkevärava kasutaja isikuandmed kustutatakse 3 aastat pärast kasutaja konto deaktiveerimist või arhiveerimist kõikidest tellimustest.
* Tellimus koos kõigi andmetega kustutatakse täielikult 7 aastat pärast tellimuse vastuvõtmist või tühistamist.


[END]

[START]

## Statistika

Statistika moodul annab asutusele ülevaate Tõlkeväravas tehtud tellimuste arvust ja mahtudest. Statistika lehte saavad vaadata kasutajad, kelle rollile on lisatud privileeg „Statistika mooduli ligipääs“. Statistika lehel on eelseadistatud filtrid ja neid ei pea ise seadistama. 

Tõlkeväravast saab statistika andmed alla laadida CSV-failina. CSV-faili MS Excelis avamiseks toimi järgmiselt: 1) ava MS Excel; 2) klõpsa ülamenüü nupule „Andmed“ (Data); 3) seejärel klõpsa nupule „Teksti-/CSV-failist“ (From Text/CSV); 4) nüüd vali oma arvutist soovitud CSV-fail; seejärel avaneb eelvaate aken, mis pakub valikuid kuidas andmeid importida soovitakse.

[BREAK]

**Statistika vaatamine**

Rippmenüüst saab määrata kolm väärtust: andmete grupi, ajatüübi ja kuupäeva.

Andmete grupeerimise valikud
* „Tellimuste statistika“ – tellimused tüübi, staatuse, arvu ja maksumuse järgi
* „Tellimuste laiendatud statistika“ – tellimused tüübi, staatuse, siltide, arvu ja maksumuse järgi
* „Alamtellimuste statistika“ – alamtellimused tüübi, staatuse, mahu, arvu, allahindluse ja maksumuse järgi
* „Alamtellimuste laiendatud statistika“ – alamtellimused tüübi, keelepaari, staatuse, siltide, mahu, arvu, allahindluse ja maksumuse järgi
* „Ülesannete statistika“ – ülesanded tüübi, staatuse, mahu, arvu, allahindluse ja maksumuse järgi
* „Ülesannete laiendatud statistika“ – ülesanded asutuse, tüübi, staatuse, keelepaari, siltide, mahu, arvu, allahindluse ja maksumuse järgi

Näiteks kui soovid näha viimase kuu jooksul lõpetatud tellimuste arvu tellimuse tüübi kaupa, vali „Tellimuste statistika“ ja määra soovitud ajavahemik. Kuvatud tulemustest saab soovi korral ka teatud staatusega tellimused eemaldada (nt tühistatud tellimused).

Lisaks gruppidele kuvatakse igas tulemuste tabelis ka arvulisi näitajaid (nt arv, maht, tõlkemälu kasutuse allahindlus, maksumus), mis sõltuvad valitud statistika filtrist.

**Ajavahemiku valimine**

Valida saab kolme ajavahemikku
* „Päevade kaupa“ – tellimused päeva kaupa
* „Kuude kaupa“ – tellimused kuu kaupa
* „Aastate kaupa“ – tellimused aastate kaupa

Valida saab kahte tüüpi perioodi
* „Tellimuse vormistamise kuupäev“ – loomise kuupäeva järgi
* „Tellimuse vastuvõtmise kuupäev“ – vastuvõtmise kuupäeva järgi

Rippmenüüst „Aja grupeerimine“ saad valida, kas andmeid kuvatakse päevade, kuude või aastate kaupa. Rippmenüüst „Aja arvestus“ saab valida, kas soovitava perioodi andmeid kuvatakse tellimuse vormistamise või vastuvõtmise kuupäeva järgi. Valiku tegemisel lisandub tulemuste tabelisse veerg valitud perioodiga (nt „August 2026“). Näide: „Tellimuste statistika“ + „Kuude kaupa“ + „Tellimuse vormistamise kuupäev“.

**Tulemuste eksportimine** 

Otsingutulemused saab alla laadida CSV-failina.

[END]