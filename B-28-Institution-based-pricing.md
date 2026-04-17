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

