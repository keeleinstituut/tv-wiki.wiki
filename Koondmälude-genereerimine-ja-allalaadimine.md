# Kasutajalugu ja äriloogika

### Kasutajalugu

**Kasutajana**, kes vastutab avalike tõlkemälude avaandmetesse toimetamise eest,
**tahan ma** genereerida kõikidest Tõlkevärava (TV) avalikest tõlkemäludest koondmälu ja selle alla laadida,
**et** see üles laadida Avaandmete Teabeväravasse.

---

### Äriloogika

#### 1. Genereerimise ja allalaadimise eeltingimused

Koondmälu genereerida ja alla laadida saab ainult kasutaja, kellel on järgmised privileegid:
* Asutuste tõlkemälude vaatamine
* Asutuste tõlkemälu eksport

#### 2. Nähtavuse reeglid

* Kasutaja saab genereerida koondmälu ja seda alla laadida ainult "**Avalik**" staatusega tõlkemälusid.
* Kui "Tõlkemälude listvaates" on lisaks "Avalik" staatusele aktiivne veel mõni teine staatuse nupp, siis see võimalus ei ole kasutajale kättesaadav.
* Koondmälu genereeritakse ja laetakse alla kogu nähtava andmetabeli pealt ehk **allub kasutaja poolt valitud filtritele**.

**Näide:** Kui kasutaja on aktiveerinud “Keelesuunad” filtri ja selle väärtuseks on “et_en”, siis Tõlkemälude listvaade kuvab ainult neid tõlkemälusid ning genereerimine/allalaadimine kehtib ainult neile tõlkemäludele.

#### 3. Faili formaat ja kasutaja teavitamine

* Koondmälu genereeritakse ja laetakse alla `.tmx` failitüübina.
* Kasutajat informeeritakse genereerimise ja allalaadimise protsessi toimumisest.
  * **Ettepanek:** näiteks loader nupu sees või eraldi `progress bar`'iga.
* Kasutajat informeeritakse genereerimise ja allalaadimise protsessi edukast lõppemisest.
  * **Ettepanek:** brauseri allalaadimise teavitusega.