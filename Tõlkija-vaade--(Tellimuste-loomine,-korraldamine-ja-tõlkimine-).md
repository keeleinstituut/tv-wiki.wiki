Tõlketellimuse tõlkimine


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