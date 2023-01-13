...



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
