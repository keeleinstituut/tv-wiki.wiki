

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
