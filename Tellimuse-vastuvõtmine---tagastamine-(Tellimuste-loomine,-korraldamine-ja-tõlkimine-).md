**Tellimuste tagastamine**

[TB-TTPTT-001](https://wiki.rik.ee/requirements/KT/TB-TTPTT-001) Kasutaja peab saama tõlkemälu süsteemi üles laadida.  

Tõlkemälude võimalikud formaadid on  [TB-TP-058](https://wiki.rik.ee/requirements/KT/TB-TP-058)

Tavakasutaja kõikide tõlkemälude maht saab olla kokku 1GB ( [TB-AK-023](https://wiki.rik.ee/requirements/KT/TB-AK-023) ). Ühe lisatava faili maht saab olla maksimaalselt 20MB.

Ametniku tõlkemälu maksimaalne maht ei ole piiratud.

[TB-KTT-024](https://wiki.rik.ee/requirements/KT/TB-KTT-024) Süsteem peab kasutajale automaatselt kuvama määratud tõlkemälude nimekirja. Kasutajal peab olema võimalik lisada/eemaldada automaatselt määratud tõlkemälusid.

(Selgitus: Süsteemis on asutustel oma nimekiri tõlkemäludest, lisaks üldine tõlkemälu. Kasutaja vaatab automaatselt määratud tõlkemälud üle ning otsustab, kas pakutud valdkonnad sobivad või mitte.)

[TB-TTPTT-002](https://wiki.rik.ee/requirements/KT/TB-TTPTT-002) Peab olema võimalik märkida tõlketellimust lõpetatuks. Lõpetamise korral:

määrab süsteem tellimuse staatuseks "Lõpetatud",

tellijale saadab süsteem teavituse, et tellimus on lõpetatud.


**Lõpetatud tellimuse vastuvõtmine**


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