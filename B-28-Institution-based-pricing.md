# Introduction


Currently all pricing is managed under the vendor's database (Teostajate andmebaas) under each vendor's main data. Meaning that each vendor has defined skills, language pairs and unit prices attached to them. In addition to that, system will have institution based pricing. Pricelist will be defined on the public institution instance level per language pair and skill and CAT-discounts are defined without language and skills but on a public institution instance level. There will be an option in "Asutuse sätted" page to choose whether the system will use institution based pricing (global for all vendors) or vendor level based pricing (per each vendor)."

In addition to public institution level pricing, each public institution can define the pricing for their external vendors (Välised teostajad). This is needed in case the public institution wants to outsource projects to external vendors (to other public institutions or to external vendor institutions). In this case, the pricing for automatic price calculation purposes is taken from the external vendor institution or other public institution price list table. More about it below. 

****Terms:****
* Public institution (Avaliku sektori institutsioon): a TV instance with all TVs features and functionalities.
* External vendor institution (Välise teostaja institutsioon): TV instance with limited features and functionalities.
* External vendor (Väline teostaja): a public institution can list another public institution OR external vendor institution as their external vendor in order to assign projects to them and request projects from them.

# Public institution pricing setting
In "Asutuse sätted" page, new setting called Pricing option, will determine whether the pricing for the institution will be institution based or vendor based.
* Setting name: "Asutuse hinnastamine" (Institution pricing model)
* Dropdown: 
    * "Asutusepõhine hinnastatamine" (default option) - Institution based pricing
    * "Teostajapõhine hinnastamine" - Vendor based pricing

# Public institution level pricing
In order to introduce public institution level pricing, we need new subsection under the main menu "Tehnilised Sätted" page. New subsection will be called "Hinnakirjad" with the following functionalities:
* Button "+ Lisa keelesuund" which will open an overlay:
    * Title: "Asutusele keelepaaride valimine"
    * Description: "Valida saab ühe lähtekeele ja ühe või mitu sihtkeelt. Valides rohkem kui ühe sihtkeele tuleb arvestada, et valitud keeltele saad sisestada ühed ja samad hinnad. Kui soovid igale keelepaarile sisestada erinevad ühiku hinnad, siis tuleb iga keelepaar sisestada eraldi."
    * Dropdowns: "Lähtekeel" and "Sihtkeel" (both mandatory to select)
    * Filling in the languages (use the same language list order, as is under Lisa tellimus; where most popular languages are on top of the list), user can click "Edasi" (Next), which leads the user to the page where they can select skills:
        * Title: "Asutusele oskuste määramine"
        * Description: "Määra asutusele oskused, millele soovid ühikuhinnad lisada."
        * "Lähtekeel" (source language) and "Sihtkeel(ed)" (target language(s)) are listed and skills are displayed below, where user can select the desired skills.
        * After selecting the desired skills, user can go next and system displays the page where they can define the unit prices for each skill selected. 
            * Title: "Hinnakirja muutmine"
            * Description: "Määra oskusele ühikupõhised hinnad. Juhul, kui mõnda arvestusühikut asutuses ei kasutata või puudub kokkulepitud hind, siis võib jätta selle ühiku hinnaks nulli.
            * System displays table listing skills and units. (e.g. Tõlkimine: Tähemärk, Sõna, Lehekülg, Minut, Tund, Min tasu)
            * Once user fills in the unit prices, they can save the pricing list, which will bring user back to "Tehnilised sätted" language pairs, skills and prices listed under "Koondhinnakiri". 

## Privileges
Prices can be added, deleted and modified only by user with the following privileges:
* Asutuse hinnakirja vaatamine - allows to see "Tehnilised sätted" page, therefore also the pricing list
* Asutuse hinnakirja muutmine - allows to modify "Tehnilised sätted" page, therefore also the pricing list


# Vendor institution pricing
Each public institution can define which other institution (public institution or vendor institution) is their external vendor. In addition to that, each public institution can define the pricing list for each of their external vendors. So that if the public institution wants to outsource some work, the unit pricing info for the external vendor institution is automatically taken from the external vendor institution's pricing list.

* Create new main menu item called "Välised teostajad", below "Teostajate andmebaas" menu.
* Current vendor database menu item UI text is "Teostajate andmebaas", please rename this to "Teostajad". This makes the menu item "Teostajad" and "Välised teostajad" easier to differentiate.
* When clicking on the menu item "Välised teostajad", system will display the following page:
    * Title: "Väliste teostajate andmebaas"
        * Tooltip "?" 
            * "Väliste teostajate andmebaas on mõeldud määramaks ära välised partnerid, nende toetatud keelesuunad, oskused ja vastav hinnakiri"
    * List here external vendors added to this list. The list is similar to the list of "Teostajate andmebaas" but with the following columns: Asutuse nimi, Meiliaadress, Telefoninumber, button "Vaata"
    * Button "Vaata" will open the external vendors detail page where user can see the following functionality:
        * External vendor details: Asutuse nimi, Meiliaadress, Telefoninumber. This data is taken from the external vendor institution's "Asutuse sätted", and cannot be modified by public institution. 
        * "Analüüsipõhine soodustus" (for CAT analysis)
        * "Hinnakiri" (price list) - similar price list as we have for Vendors at the moment.
            * Title: "Hinnakiri"
            * Button: "+ Lisa keelesuund" which will allow user to add more languages and skills, and define the unit pricing for these.
            * Table with the following columns: Keelesuund, Asks, Tähemärk, Sõna, Lehekülg, Minut, Tund, Min tasu. (Buttons for editing and deleting the whole language, and skills from the language. 
    * Button: "Lisa väliseid teostajaid"
        * Clicking on the button, the system will display a similar pop-up to when adding Vendors to the project.
            * Title: "Väliste teostajate valimine"
            * Description: Määra väline teostaja, kellele soovid päringuid ja tellimusi saata ning hinnakirja sisestada."
            * Page displays the list of all public and vendor institutions with the following columns: Asutuse nimi (institution name), Meiliaadress (institution email), Telefoninumber (institution phone).
            * User can select one institution at the time. Once selected, user can press next and then is directed to the next page:
                * Title: "Väliste teostajate keelepaaride märamine"
                * Description: "Valida saab ühe lähtekeele ja ühe või mitu sihtkeelt. Valides rohkem kui ühe sihtkeele tuleb arvestada, et valitud keeltele saad sisestada ühed ja samad hinnad. Kui soovid igale keelepaarile sisestada erinevad ühiku hinnad, siis tuleb iga keelepaar sisestada eraldi."
                * Dropdowns: "Lähtekeel" and "Sihtkeel" (both mandatory to select)
                * Filling in the languages, user can click next, which leads the user to the page where they can select skills:
                    * Title: "Välistele teostajatele oskuste määramine."
                    * Description: "Määra asutusele oskused, millele soovid ühikuhinnad lisada."
                    * "Lähtekeel" (source langugage) and Sihtkeel(ed)" (target language(s)) are listed and skills are displayed below, where user can select the desired skills.
                    * After selecting the desired skills, user can go next and system displays the page where they can define the unit prices for each skill. 
                        * Title: "Hinnakirja muutmine"
                        * Description: "Määra oskusele ühikupõhised hinnad. Juhul, kui mõnda arvestusühikut asutuse puhul ei kasutata või puudub kokkulepitud hind, siis võib jätta selle ühiku hinnaks nulli."
                        * System displays table listing skills and units. (e.g. Tõlkimine: Tähemärk, Sõna, Lehekülg, Minut, Tund, Min task)
                        * Once a user fills in the desired prices, they can save the price list, which will bring the user back to "Välised teostajad" main menu page, where they can see all vendors listed "Väliste teostajate andmebaas".

## Privileges
* "Väliste teostajate vaatamine" - allows to access the page but not modify anything
* "Väliste teostajate haldamine" - allows to add/remove external vendors, allows to define the price list, allows to define "Analüüsipõhine soodustsus")


