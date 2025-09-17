### Eeldused

Kasutajal peavad olema täidetud järgmised privileegid:
- Avaliku tõlkemälu avaldamine avaandmetesse - UUS PRIVILEEG
- Tõlkemälu halduse sätete vaatamine - UUS PRIVILEEG
- Tõlkemälu halduse sätete muutmine - UUS PRIVILEEG

---

### Vaikimisi vaade

Kui eeldustega kasutaja on “Tehnilised sätted” lehel, näeb ta “Tõlkemälu halduse sätted” blokki järgmiste väljade ja väärtustega (read-only):

**Avaldamise seaded**

- **Avaldamise sagedus:** `[Väärtus: Kasutaja poolt viimati antud väärtus / Vaikimisi väärtus: Kord kvartalis]`
- **Automaatne avaldamine aktiivne:** `[Väärtus: Kasutaja poolt viimati antud väärtus / Vaikimisi väärtus: Ei]`

_Peadiku "Tõlkemälude halduse sätted" juures on tooltip:_
_Siit saate hallata kõikide teie asutuse avalike tõlkemälude automaatse avaldamise sätteid avaandmete Teabeväravasse. Muudatused siin kehtivad kõikidele asutuse avalikuks märgitud tõlkemäludele, mille puhul on automaatne avaandmetesse avaldamine aktiveeritud._

- Nupp: **Redigeeri**

---

### Redigeerimise vaade

Kui kasutaja vajutab nuppu “Redigeeri”, saab ta lisada/muuta järgmiste väljade väärtusi:

- **Avaldamise sagedus**
  - Tüüp: Dropdown
  - Valikud: Kord kuus, Kord kvartalis, Kord 6 kuu tagant, Kord aastas
  - _Tooltip:_ Iga valiku korral toimub automaatne avaldamine valitud perioodi esimesel kuupäeval. Nt. “Kord kvartalis” valiku puhul toimub automaatne avaldamine järgmistel kuupäevadel: 1. jaanuar, 1. aprill, 1. juuli ja 1. oktoober.

- **Automaatne avaldamine aktiivne**
  - Tüüp: Toggle switch
  - Valikud: Jah/Ei
  - _Tooltip:_ Valik kehtib kõikidele Teie asutuse tõlkemäludele, mille kasutuseks on määratud “Avalik” ja millel “Automaatne avaandmetesse avaldamine” on määratud aktiivseks.

- Nupud: **Tühista** | **Salvesta** (nupp on aktiivne ainult, kui väärtusi on muudetud)

---

### Salvestamise hoiatus

Kui kasutaja vajutab nuppu “Salvesta”, näeb ta modaalset akent.

**Kui "Automaatne avaldamine aktiivne" = Jah:**
- **Päis:** Avaldamise aktiveerimine
- **Tekst:** Olete aktiveerimas automaatse avaandmetesse avaldamise. See tähendab, et kõigi teie asutuse avalike tõlkemälude sisu hakatakse avaldama vastavalt valitud sagedusele. Kas olete kindel, et kõik avalikud mälud on kontrollitud?
- **Nupud:** **Jah, aktiveeri** (Primary CTA) | Jätka redigeerimist (Secondary CTA)

**Kui "Automaatne avaldamine aktiivne" = Ei:**
- **Päis:** Avaldamise täielik peatamine
- **Tekst:** Olete deaktiveerimas automaatse avaandmetesse avaldamise. See peatab kõikide teie asutuse avalike tõlkemälude sisu saatmise teabeväravasse. Juba avaldatud andmed jäävad alles. Kas olete kindel?
- **Nupud:** **Jah, peata** (Primary CTA) | Jätka redigeerimist (Secondary CTA)

---

### Tegevuse tulemus

- **Vajutades "Primary" nuppu:** Muudatused salvestatakse. Kasutaja näeb rohelist `success toast` sõnumit ja naaseb lugemisvaatesse.
- **Vajutades "Secondary" nuppu:** Kasutaja naaseb redigeerimise vaatesse.
- **Vajutades "Tühista" nuppu:** Redigeerimise vaade sulgub ja ühtegi valikut ei salvestata.