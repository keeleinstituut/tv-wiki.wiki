# Introduction
Previously all pricing was vendor based. Meaning that each vendor defined what are the language pairs and skills they support and what is the price per language pair and skill. It is no longer needed to define price per vendor. Vendor still needs to define the language pairs and skills but no pricing. Pricing will be defined on the institution level the same way - per language pair and skill. 

In addition to institution level pricing, each Public institution can define the pricing for their partner institutions. This is needed in case the public institution wants to outsource orders to external partners. In this case, the pricing is taken from the Partner Institution pricing list table. More about it below. 

# Institution level pricing
In order to introduce institution level pricing, we need new chapter under the Tehnilised Sätted page. New chapter will be called Hinnakiri with the following functionality:
* Button "+ Lisa keelesuund" which will open an overlay:
    * Title: Asutusele keelepaaride valimine
    * Description: Valida saab ühe lähtekeele ja ühe või mitu sihtkeelt. Valides rohkem kui ühe sihtkeele tuleb arvestada, et valitud keeltele saad sisestada ühed ja samad hinnad. Kui soovid igale keelepaarile sisestada erinevad ühiku hinnad, siis tuleb iga keelepaar sisestada eraldi.
    * Dropdowns: Lähtekeel and Sihtkeel (both mandatory to select)
    * Filling in the languages, user can click next, which leads the user to the page where they can select skills:
        * Title: "Asutusele oskuste valimine"
        * Description: "Määra asutusele oskused, millele soovid ühikuhinnad lisada."
        * Lähtekeel (source langugage) and sihtkeel(ed) (target language(s)) are listed and skills are displayed below, where user can select the desired skills.
        * After selecting the desired skills, user can go next and system displays the page where they can define the prices per skills. 
            * Title: Hinnakirja muutmine
            * Description: Määra oskusele ühikupõhised hinnad. Juhul, kui mõnda arvestusühikut asutuse puhul ei kasutata või puudub kokkulepitud hind, siis võib jätta selle ühiku hinnaks nulli.
            * System displays table listing skills and units. (e.g. Tõlkimine: Tähemärk, Sõne, Lehekülg, Minut, Tund, Min task)
            * Once user fills in the desired prices, they can save the pricing list, which will bring user back to Tehnilised sätted page, where they can see the language pairs, skills and prices listed.

## Privileges
Prices can be added and modified only by user with the following privileges:
* Asutuse hinnakirja vaatamine - allows to see Tehnilised sätted page, therefore also the pricing list
* Asutuse hinnakirja muutmine - allows to modify Tehnilised sätted page, therefore also the pricing list


# Partner institution pricing
Each public institution can define which other institution is their partner. In addition to that, each public institution can define the pricing list for their partner. So that if the public institution wants to outsource some work, the pricing for the partner institution is automatically taken from the partner institution pricing list.

* Create new menu item called "Välised Partnerid", below Tehnilised Sätted.
* When clicking on the menu item, system will display the following page:
    * Title: Välised Partnerid
        * "?" 
    * List of already selected partners. Similar to the list of Teostajate andmebaas but with the following columns: Asutuse nimi, Meil, Telefoninumber, button "Vaata hinnakirja"
    * Button "Vaata hinnakirja" will lead the user to external partner detail page where they are presented the following functionality:
        * External partner details: Asutuse nimi, Meil, Telefoninumber. Taken from the external partner institution, cannot be modified. 
        * Analüüsipõhine soodustus (for CAT analysis)
        * Hinnakiri (price list) - similar price list as we have for Vendors at the moment.
            * Title: Hinnakiri
            * Button: "Lisa keelesuund" which will allow user to add more languages and skills, and define the pricing
            * Table with the following columns: Keelesuund, Asks, Tähemärk, Sõna, Lehekülg, Minut, Tund, Min tasu. (Buttons for editing and deleting the whole language, and skills from the language. 
    * Button: "Lisa väliseid partnerid"
        * Clicking on the button, system will display similar pop-up to when adding Vendors to the order.
            * Title: Väliste partnerite valimine
            * Description: Määra partner, kellele soovid pakkumisi saata ning nende hinnakiri.
            * Page displays the list of all institutions with the following columns: Asutuse nimi (institution name), Meil (institution email), Telefoninumber (institution phone).
            * User can select one institution at the time. Once selected, user can press next and then is directed to the next page:
                * Title: Partner asutusele keelepaaride valimine
                * Description: Valida saab ühe lähtekeele ja ühe või mitu sihtkeelt. Valides rohkem kui ühe sihtkeele tuleb arvestada, et valitud keeltele saad sisestada ühed ja samad hinnad. Kui soovid igale keelepaarile sisestada erinevad ühiku hinnad, siis tuleb iga keelepaar sisestada eraldi.
                * Dropdowns: Lähtekeel and Sihtkeel (both mandatory to select)
                * Filling in the languages, user can click next, which leads the user to the page where they can select skills:
                    * Title: "Partner asutusele oskuste valimine"
                    * Description: "Määra asutusele oskused, millele soovid ühikuhinnad lisada."
                    * Lähtekeel (source langugage) and sihtkeel(ed) (target language(s)) are listed and skills are displayed below, where user can select the desired skills.
                    * After selecting the desired skills, user can go next and system displays the page where they can define the prices per skills. 
                        * Title: Hinnakirja muutmine
                        * Description: Määra oskusele ühikupõhised hinnad. Juhul, kui mõnda arvestusühikut asutuse puhul ei kasutata või puudub kokkulepitud hind, siis võib jätta selle ühiku hinnaks nulli.
                        * System displays table listing skills and units. (e.g. Tõlkimine: Tähemärk, Sõne, Lehekülg, Minut, Tund, Min task)
                        * Once user fills in the desired prices, they can save the pricing list, which will bring user back to Välised partnerid page, where they can see All partners listed.

## Privileges
* Väliste partnerite vaatamine - allows to access the page but not modify anything
* Väliste partnerite manageerimine - allows to add/remove partners, allows to define the price list, allows to define "Analüüsipõhine soodustsus)


