# [TP-TS](https://wiki.rik.ee/requirements/KT/TP-TS) - Tõlketeenuse osutamise töövoo seadistamine. 
**Töövoog esindab äriprotsessi ja määratleb, kuidas dokument süsteemist läbi liigub. Töövoog näitab ka, kes on tööülesande algataja, kes peab selle lõpetama või kinnitama.**

Tõlketeenuse tellimine, nõuded , ID: [TB-TT-003](https://wiki.rik.ee/requirements/KT/TB-TT-003) - Peab olema võimalik seadistada tõlketeenuse tellimise töövoogu (kirjeldatud TO-BE tugiprotsessi [TP-TS](https://wiki.rik.ee/requirements/KT/TP-TS) nõuetes alates [TB-TP-024](https://wiki.rik.ee/requirements/KT/TB-TP-024) kuni [TB-TP-033](https://wiki.rik.ee/requirements/KT/TB-TP-033) ):
1. osalejate lisamine/eemaldamine (osaleb ainult tellija või tellija ja tõlkekorraldaja);
2. sammude lisamine/eemaldamine (näiteks kõik tellimused saadetakse tõlkebüroole ja majasisese tegevuse sammud ei ole vajalikud). 

**Esimeses etapis me ei lase kasutajal kasutajaliidese kaudu töövoogusid muuta. Eelseadistatud töövood luuakse admin vaates.**
          
[TB-TP-025](https://wiki.rik.ee/requirements/KT/TB-TP-025) Peab olema võimalik seadistada tõlketeenuse töövoogu nii asutuse, valitsemisala kui ka kõikide kasutajate jaoks. I etapp admin kasutaja poolt

[TB-TP-026](https://wiki.rik.ee/requirements/KT/TB-TP-026) Tõlketeenuse töövoogu on võimalik seadistada selliselt, et üks kasutaja täidab mitut rolli.

[TB-TP-027](https://wiki.rik.ee/requirements/KT/TB-TP-027) Tõlketeenuse töövoos sisalduvad tegevused peavad üldjuhul käivituma üksteise järel – järgmise tegevuse käivitumiseks peab eelmine tegevus olema lõpetatud (nt toimetamist saab alustada siis, kui tõlkimine on lõpetatud).

I etapis:    
kirjalik tõlkimine   
suuline tõlge   
toimetamine (funktsionaalsus puudu I etapis, kuid töövoo osana on olemas)   

[TB-TP-028](https://wiki.rik.ee/requirements/KT/TB-TP-028) Kui tõlketeenuse töövoos täidab üks kasutaja mitut rolli, peab olema võimalik käivitada paralleelne töövoog - kõik tööülesanded (nt tõlkimine, toimetamine) edastatakse samaaegselt vastavale kasutajale.

[TB-TP-029](https://wiki.rik.ee/requirements/KT/TB-TP-029) Peakasutaja või süsteemihalduri õigustega kasutaja eelseadistab süsteemis kasutatavad tõlketeenuse töövood.

[TB-TP-030](https://wiki.rik.ee/requirements/KT/TB-TP-030) Kasutajal, kes soovib tõlketellimust edastada teistele süsteemi kasutajatele, peab olema võimalik valida sobiv eelseadistatud tõlketeenuse töövoog kõigi asutusega seotud terviktöövoogude hulgast.

[TB-TP-033](https://wiki.rik.ee/requirements/KT/TB-TP-033) Töövoo tegevusele peab saama määrata tähtaega.