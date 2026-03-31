# Input requirements
Cross-Agency/Inter-Institutional Resource Sharing ("Cross-Usage")

Kätlin: Move inter-agency communication between translation managers—which currently occurs via email and phone—into the Translation Gateway (TV). Enable the redirection of orders to other agencies.

## TPM View

* Efficient Quoting: As a TPM, I want the ability to request quotes directly within an order so that the quoting process is efficient and follows established rules.

* Multi-Partner Requests: As a TPM, I want to be able to request quotes from multiple partners simultaneously to save time and ensure all participants receive identical terms.

* Integrated Workflow: The Translation Gateway must not become just another "mailbox"; the solution must allow external partners (translation agencies, government institutions) to respond within the Gateway so the system can continue managing the workflow.

* Cascading Requests: The system must support sending queries to partners using a cascade method, automatically monitor maximum response times, and notify the translation coordinator if a deadline passes without a response.

* File Confidentiality: As a coordinator, I want the option to choose whether or not to attach a file to a quote request to ensure material confidentiality when necessary.

* Notifications & Visibility: As a coordinator, I want to send notifications regarding quote results to participants from within the system and make files visible to them if needed.

* Automated Responses: As a coordinator, I want to generate automated responses for quotes and have the ability to adjust them manually when necessary.


## Additional requirements gathered from interviews

* Not everyone is using TV. Some partners are outside the Estonia and therefore cannot use TV. In this case, we need to be able to support handling external orders via email.

* Orders should not be sent automatically to external parters. It should be possible to select partners manually as well. 

* It should be possible to mark if translation memory can be updated while translation is done.

* It must be possible to crypt translation files

* It must be possible to ask for offers before assigning the orders to someone for work


### Solution

## Sourcing quotes (Pakkumiste võtmine)

Precondition: Order is created
* TPM opens up the order and navigates to sub-order
* TPM navigates to Pakkumised (Quotes)
    * Pakkumised will be a new sub-page, next to "Tõlkimine" page
    * Permissions for the page:
        * "Pakkumiste manageermine" - Full permissions to modify everything on the page
        * "Pakkumistele reageerimine" - External vendor who can make an offer for the vendor, decline the offer, comment
    * TPM ("Pakkimiste manageerimine" permission enabled) sees the following on "Pakkumised" page:
        * Page will be design wise similar to Tõlkimine page
        * TPM can split the assignment "Jaga ülesanne"
            * Informative text: "Soovi korral saab pakkumise jagada mitmeks, et küsida pakkumist spetsiifilistele osadele tööst. Hiljem teostajatele tööd jagades, peab arvesse võtma pakkumiste detaile."
        * TPM can add partners to ask offers by clicking on "Lisa andmebaasist"
            * Similar page to "Teostajate valimine" will pop up on clicking on "Lisa andmebaasist" button
                * Text: "Vali partnerite vale, kelle käest soovid pakkumist saada"
                * Page presents list of people who have permission "Pakkumistele reageerimine" and "Lepingupartneri ärinimi" is defined
                * Columns for the list: Name, Lepingupartneri ärinimi
        * TPM can select one or multiple partners
        * After selecting partners, TMP is navigated back to Pakkumised page:
            *  List of partners is presented to TPM similar manner to as in Tõlkimine page but with following functionality:
                * List of selected partners is ordered with numbers.
                    * Columns: Nimi, Lepinguline Ärinimi, Staatus (Possible statuses: Pakkumine tehtud, Aegunud, Keeldutud, Ootel) 
                * TPM is able to reorder the list with drag and drop functionality
                * TPM is able to delete partner from the selected list
            * TPM can select either to send out request for offer for everyone at the same time by enabling "Saada kõigile korraga" OR
                * By selecting this option, Page displays an option to define the deadline by when the partners must reply.
                    * Pages displays an option to set "Pakkumisele vastamise tähtaeg" - Date and time when the reply is expected. 
            * ... OR TPM can select to send out offer in cascade mode in priority order.
                * By selecting this option, Page displays an option to define reaction time by when the pattern must react, otherwise the offer will be sent out to the next partner in the list.
                    * Pages displays an option to set hours and minutes for the reaction time. 
                        * Reaction time counter starts as soon as the request for orders are sent out.
                        * Reaction time counter stops as soon as the parter has sent the offer
                        * Reaction time counter restarts when the order request is declined or is overdue. In this case, the order request is sent to the next partner in the list.
            * TPM can select whether the translation files are included in the offer request or not. (checkbox or toggle - By default not enabled).
            * TPM can select if the files are crypted or not
            * TPM can add Information about the order request: "Tellimuse detailid" (Order details): must be textbox field where TPM can describe the order, number of characters, pages, etc
            * TPM can define "Maht" - same option as we have in "Tõlkimine" page but without "Teostaja" row
            * Once all details are defined, TPM can send out the order to everyone by clicking: "Saada tellimus partneritele"  (Button under each sub-order)


 
