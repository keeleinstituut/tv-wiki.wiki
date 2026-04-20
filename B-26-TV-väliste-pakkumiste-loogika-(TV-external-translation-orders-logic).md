
# External translation requests (Välise tõlke päring)

## Introduction
Although, public institutions have their own internal translators, often it happens that additional help is needed. In order to accommodate the need for translations, external companies are included. 
In case of external translations, there is a separate flow to include the private translation companies. The following chapters are describing the flow and details of including external translation companies.

## Translation request (Tõlke päring)

### Description
Public institutions TV provides a functionality to send translation order request to private and public companies. The ones who received the request can either accept the work or decline it. On agreement, the actual order will be shared with them, which enables the translation company to see the details of the order, access TM, manage the translation order (add Vendors, translate, deliver the order). Once the order is finished on the side of translation company, order is also updated on the requestor (public instance) side. 

### User flow - Sending out new Request(päring)
* Precondition: Both public institution and private translation company have their own TV institution

* Create new translation order that contains multiple activities (e.g. tõlkimine, toimetamine, ülevaatus)
* As a TPM, navigate to translation order page and open sub-order
* System displays the translation order sub-page containing the following sub-pages: Üldinfo, Tõlkimine, Toimetamine, Ülevaatus
* Navigate to assignment page - Tõlkimine or Toimetamine
    * Assignment page contains the exact functionality as it was but additionally, there is a button "Koosta päring" , next to "Lisa andmebaasist" button.
        * "Koosta päring" button is available for clicking only if there are no Vendors assigned to this assignment. 
        * "Koosta päring" button is available for clicking only if user has "Päringute manageerimine" privilege.
        * Clicking on the "Koosta päring" button will display the following functionality:
            * Informative text: "Vali partnerid, kellele tahad saata päringu"
            * List of Partners user can select from:
                * The list contains the list of institutions that are marked as partners in External Partners(Välised Partnerid) page.
                * TPM can select one or multiple partners
                * Following columns are displayed for the Partners list: Asutuse nimi (Name of the institution, Mail(Institution email, Maksumus (price))
                * TPM can reorder selected partners
                * TPM can remove selected partners
                * TPM can select sending out the order in cascade mode. If not selected then request will be sent out to every partner selected.
                    * If Cascade mode is selected then user can define the reaction time in minutes (30, 60, 120, 180)
                        * Reaction time counter starts as soon as the request for orders are sent out to institution
                        * Reaction time counter stops as soon as the institution has accepted the request (päring)
                        * Reaction time counter restarts when the order request is declined or is overdue. In this case, the order request is sent to the next partner in the list.
                    * If Cascade mode is not selected then user can define the deadline (Päringu tähtaeg) for the request in date/time format.
            * Erijuhised päringu kohta - Option to describe Request special instructions (textbox)
            * Option to choose whether Order files are included with the request or not.
            * Option to upload files to include with the request. Uploaded files will be listed on the same page. 
            * Option to set if the Price is included or not within the request. If price is included in Request then it is calculated automatically based on the external partner prices. If not included then non of the partners will be sent the price. By default, price included.(This is because sometimes the requestor wants to just ask for the price)
            * Option to set Maht/Price for everyone. Same "Maht" as we have for Orders. If defined then overrides the price/maht for every partner. 
            

        * After selecting the desired partners and defined all other options, system sends out the requests and navigates use to the previous page where the system displays the following:
            * New section appears in corresponding assignment page, below the "Teostajad" list: Päringud välistele partneritele (Requests to External Partners)
            * Selected partners are displayed on the corresponding assignment page (e.g. Tõlkimine) with the following columns: Institutsiooni nimi, either Reageerimise aeg(reaction time) or Päringu tähtaeg (Request deadline) Staatus (possible statuses: Päringule vastatud (Responded to request), Aegunud (Expired), Keeldutud (Declined), Ootel (Pending), Aksepteeritud(accepted))
            * Following notification email is sent out all the partners:
               1. New request is received: 
                   * Message reference: 18
                   * Title: "Uus tõlketellimuse päring"
                   * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}”

 

### User flow - Receiving request (Päring)
* Precondition: Translation order request is created and sent out to institutions
* Email notification is sent to external Partners email:
    * 1. New request is received: 
           * Message reference: 18
           * Title: "Uus tõlketellimuse päring"
           * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}”
* External institution logs in and has permissions to see and respond the requests (permission: "Päringutele vastamine" is enabled)
* User navigates to Tellimused sub page called "Päringud" (requests)
    * User is presented Päringud page containing the following:
        * Title: Päringud with "?" enabling user to learn about the page
        * Filtering options based on the request statuses: Päringule vastatud (Responded to request), Aegunud (Expired), Keeldutud (Declined), Ootel (Pending), Aksepteeritud (Accepted)
        * Search field enabling user to search requests
        * List of requests with following columns:
            * Tellimuse ID (Order ID)
            * Tellija (Requestor name (institution name))
            * Mail (Requestor contact email (TPM email))
            * Tüüp (Order type (Tõlkimine, suuline tõlkimine, Toimetamine, etc))
            * Keelesuunad (Language pair or language in case of verbal translation)
            * Staatus (Request status)
            * Päringu tähtaeg (request deadline or reaction time)
                * If tähtaeg is set then we we just show the date and time
                * If reaction time is set then the system calculates the date and time based on the time when the request was sent out and what is the reaction time set. (e.g. Request was sent out 15.04.2026 13.00 and reaction time is set to 60 min then Tähtaeg= 15.04.2026 14.00)

        * User opens newly created request and system navigates user to selected Päring page:
            * Päringu detailid (Request details)
                * Päringu andmed (Requestor information)
                    * Nimi (Requestor name)
                    * Asutus: institution name
                    * Meil (institution email)
                    * Telefon (institution phone nr)
                    * Päringu erijuhised (Request special instructions)
                    * Päringu tähtaeg (Deadline)
                * Tellimuse andmed (Order information)
                    * Tellimuse ID (Order ID)
                    * Tellimuse tüüp (Order type)
                    * Valdkond
                    * Tähtaeg
                        * In case of Verbal translation: Algusaeg and Kestus; and Type: (Kohttõlge/Kontakttõlge and Address/Link)
                    * Lähtekeel
                    * Sihtkeel
                    * Lähtefailid (if shared)
                    * Maht
                * Päringule vastamine (Responding to the request)
                    * Maht (If not filled in, requestor will automatically use the proposed maht)
                    * Comments
                    * From this page user can do the following:
                        * User can decline the request. Status is set to declined(Keeldutud) after selecting this option. Here stops the flow for the institution.
                            * Confirmation window is presented to user where user must add a comment before they can decline the request.
                            * Once this happens, External Partner no longer can edit/react/respond to the Request. Additionally, any of the shared files are no longer available for the External Partner. Basically, Request is now closed for the external Partner.
                            * Respective notification email is sent to Requestor(see email example below) 
                        * If user fails to react to request within the reaction time then the request is automatically set to expired(Aegunud)
                            * Once this happens, External Partner no longer can edit/react/respond to the order. Additionally, any of the shared files are no longer available for the External Partner. Basically, Request is now closed for the external Partner.
                            * Respective notification email is sent to Requestor(see email example below) 
                        * If user accepts the request then corresponding trigger is sent to requestor. 
                            * Additionally, informative message is shown to user: "Päring vastu võetud ja edastatud tellijale ülevaatamiseks."
                            * Respective notification email is sent to Requestor(see email example below) 
  

### User flow - Managing request responses
* Precondition: Request is created, sent out to external partners and there are multiple responses from the external partners.
* Respective email messages are sent to TPM who owns the Request:
    * 1. Request accepted: 
           * Message reference: 19
           * Title: "Tõlketellimuse päring vastu võetus"
           * Message: "Tõlketellimuse päring ${projectID} vastu võetud”

       1. Request declined: 
           * Message reference: 20
           * Title: "Tõlketellimuse päringust keelduti"
           * Message: "Tõlketellimuse päringust ${projectID} keelduti”

       1. Request expired: 
           * Message reference: 21
           * Title: "Tõlketellimuse päring aegus"
           * Message: "Tõlketellimuse päring ${projectID} aegus”

* TPM logs in to the institution and navigates to Tellimused>Specific order>Sub-order>Specific assignment
* Assignment(e.g. Tõlkimine) page displays the following:
    * Each Partner is listed with respective statuses, based on their response.
    * TPM can click on the partner name to expand the additional details:
        * Comments/notes from the external partner (Also comment added in case of the partner declined the request)
        * Contact details, etc
    * User can now select which partner will work on the order by selecting one of the partners. User can select only that partner who accepted the order.
        * TPM will click on the partner name, in modal where comments from the partners are displayed, is also a button: "Aksepteeri päring ja jaga tellimust" (Accept the response and share the order). 
        * Once the selection is made and the order is sent out, Päring flow will stop here.
            * "Teostajad" section will be populated with the data once the partner TPM has assigned the vendor,
        * Notification email is sent to External Partner PM:
            * 1. PM registers the project:
                * Message reference: 11
                * Title: "Tellimus registreeritud"
                * Message:  "Tellimus nr ${projectID} on registreeritud.”

### User flow - External partner order management
* Preconditions: Request was accepted by external partner and Requestor has assigned the order to external partner
* External partner TPM receives the notification email:"Tellimus registreeritud"
* External partner TPM logs to TV instance and navigates to Tellimused>Specific order
    * External Partner TPM can now see the order there
    * External partner TPM expands the sub-order and lands on the Üldinfo page.
        * System displays the same information as for regular orders:
            * Tähtaeg(deadline) - Date and time
                * In case of Verbal translation order: Algusaeg, Kestus, translation type: Kontakttõlge/Kaugtõlge and respectively Asukoht/Link.
            * Lähtefailid (files) but no option to add additional input files.
            * Option to add translated files
            * TPM now can assign the order to Vendor 

* External partner TPM can navigate to Tõlkimine, Toimetamine and other pages if accepted and shared within the Request.(except Ülevaatus, because this is only available for the Requestor)
* Only the Vendor who was assigned to the Order can access the Order and see the details. Other Vendors cannot do that.
* The institution who is not the owner of the initial order but is the external partner, must not see the list of External partners within the Order. Additionally, External partners must not be able to create their own requests within the project that was shared with them.
* Once order is translated and all required steps are finished (e.g.Tõlkimine marked as Done, Toimetamine marked as Done) then respective notification is sent also to Requestor TPM:
    * 1. Project is ready to be reviewed by the client (all the sub-projects of a project have been completed OR the project has been corrected): 
           * Message reference: 12
           * Title: "Tellimus ülevaatamiseks valmis"
           * Message: "Tellimus nr ${projectID} on ülevaatamiseks valmis.” 
* Once the Ülevaatus is done by Client has accepted the order, the flow stops here for the External Partner TPM and no changes can be made to the order. Additionally, files included to the project cannot be accessed anymore.
* All activities done with the order are logged in audit log respective audit log.



