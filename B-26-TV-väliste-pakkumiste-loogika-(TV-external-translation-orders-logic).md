
# External translation requests (Välise tõlke päring)

## Introduction
Only some public institutions assign orders exclusively to their internal in-house vendors(teostajad), editors(toimetajad), interpreters(tõlgid), etc; some institutions assign to both internal in-house vendors and also external vendors (language service companies (hankelepingupartnerid) like OÜ-s or FIE-s who); and some institutions assign orders exclusively to external vendors (they don’t have in-house vendors). In order to accommodate the need to differentiate in-house (private person) and external vendor (company with a team of private persons) user types, external vendor organisation type is included.
In case of external vendors, there is a separate flow to include the language service companies. The following chapters are describing the flow and details of including external language service companies.

## Translation request (Tõlke päring)

### Description
Public institutions TV provides a functionality to send translation order request to external language service companies and other public institutions. The ones who received the request can either accept the order or decline it. On agreement, the actual order will be shared with them, which enables the language service company to see the details of the order, access TMs, manage the order (assign Vendors, translate, edit, deliver the order, etc order related activities). Once the order is completed(sub order status Teostatud) on the side of translation company, order is also updated on the original requestor (public institution instance) side. 

### User flow - Sending out new Request(päring)
* Precondition: Both public institution and external language service company have their own TV institution

* Create new translation order that contains multiple activities (depending on the workflow type (Tellimuse tüüp:
https://github.com/keeleinstituut/tv-wiki/wiki/2.-Klassifikaatorid,-baasfunktsionaalsus-(Klassifikaatorite-haldus-ja-k%C3%B5ige-vajalikumaid-klassifikaatorid)#14-project-type-tellimuse-t%C3%BC%C3%BCp)e.g. tõlkimine, toimetamine, ülevaatus)
* As a TPM, navigate to translation order page and open its sub-order
* System displays the order sub-page containing the following sub-pages:"Üldinfo" and its "Assignment(s) " (ülesanne) a sub-project's
task tab(s):  Üldinfo, Tõlkimine, Toimetamine, Ülevaatus
* Navigate to assignment page - Tõlkimine or Toimetamine etc
* If TPM wants to ask quote for the whole project then they must send request(päring) for each assignment separately.
    * Assignment page contains the exact functionality as is but additionally, there is a new button "Koosta päring" , next to existing "Lisa andmebaasist" button.
        * "Koosta päring" button is available for clicking only if there are no Vendors assigned to this assignment. 
        * "Koosta päring" button is available for clicking only if user has "Päringute haldamine" privilege.
        * Clicking on the "Koosta päring" button will display the following functionality:
            * Informative text: "Vali teostajad, kellele soovid päringu saata"
            * List of vendors (teostajad) a TPM can select from:
                * The list contains the list of institutions that are marked as vendors in External Vendors(Välised teostajad) page.
                * TPM can select one or multiple vendors
                * Following columns are displayed for the Vendors list: Organisatsiooni nimi (Name of the institution, e-mail(Institution email, Maksumus (price))
                * TPM can reorder selected vendors
                * TPM can remove selected vendors
                * TPM can chose to send out the order in cascade mode. If this mode is not selected then request will be sent out to every partner selected.
                    * If Cascade mode is selected then user can define the reaction time in minutes (15, 30, 60, 120, 180, 240)
                        * Reaction time counter starts as soon the request for orders are sent out to vendor institution
                        * Reaction time counter stops as soon as any of the vendor institution has accepted the request (päring)
                        * Reaction time counter restarts when the order request is declined or is overdue. In this case, the order request is sent to the next vendor institution in the list.
                    * If Cascade mode is not selected then user can define the response deadline manually ("Päringule vastamise tähtaeg") for the request in date/time format.
            * "Erijuhised päringu kohta" - Option to describe Request special instructions (textbox)
            * Option to choose whether Order files are included with the request or not.
            * Option to upload files to include with the request. Uploaded files will be listed on the same page. 
            * Option to set if the Price and volume are included or not within the request. If price and volume are included in request then it is calculated automatically based on the external vendors prices. If not included then non of the vendors will be sent the price. By default, price included.
            * Option to set Maht or Price for everyone. Same "Maht" as we have for Orders. If defined then overrides the price/maht for every vendor. 
            

        * After selecting the desired vendor institutions and defining all other details, system sends out the requests and navigates the TPM user to the previous page where the system displays the following:
            * New section appears in corresponding assignment page, below the "Teostajad" list: Päringud välistele teostajatele (Requests to External Vendors)
            * Selected vendors are displayed on the corresponding assignment page (e.g. Tõlkimine) with the following columns: "Organisatsiooni nimi", either "Reageerimise aeg"(Reaction time) or "Päringule vastamise tähtaeg" (Request deadline) "Staatus" (possible statuses: Päringule vastatud (Responded to request), Aegunud (Expired), Keeldutud (Declined), Ootel (Pending), Aksepteeritud(Accepted))
            * Following notification email is sent out all the partners:
               1. New request is received: 
                   * Message reference: 18
                   * Title: "Uus tõlketellimuse päring"
                   * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}”

 

### User flow - Receiving request (Päring)
* Precondition: Order request is created and sent out to vendor institutions
* Email notification is sent to external vendor institution email:
    * 1. New request is received: 
           * Message reference: 18
           * Title: "Uus tõlketellimuse päring"
           * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}”
* External vendor institution logs in to their instance and has permissions to see and respond the requests (privileges: "Päringute vaatamine" and "Päringutele vastamine" are enabled)
* User navigates to Tellimused sub page called "Päringud" (requests)
    * User is presented Päringud page containing the following:
        * Title: Päringud with tooltip "?" enabling user to learn about the page
        * Filtering options based on the request statuses: Päringule vastatud (Responded to request), Aegunud (Expired), Keeldutud (Declined), Ootel (Pending), Aksepteeritud (Accepted)
        * Search field enabling user to search requests
        * List of requests with following columns:
            * Tellimuse ID (Order ID)
            * Tellija (Requestor name (institution name))
            * Meil (Requestor institution contact email (TPM email))
            * Tellimuse tüüp (Order type)
            * Keelesuunad (Language pair or language in case of verbal translation)
            * Staatus (Request status)
            * Päringule vastamise tähtaeg (request reply deadline)
                * If Päringule vastamise tähtaeg is set then we we just show the date and time
                * If reaction time is set then the system calculates the date and time based on the time when the request was sent out and what is the reaction time set. (e.g. Request was sent out 15.04.2026 13.00 and reaction time is set to 60 min then Päringule vastamise tähtaeg = 15.04.2026 14.00)

        * User opens newly created request and system navigates user to selected Päring page:
            * Päringu detailid (Request details)
                * Päringu andmed (Requestor information)
                    * Nimi (Requestor name)
                    * Asutus: institution name
                    * Meil (institution email)
                    * Telefon (institution phone nr)
                    * Päringu erijuhised (Request special instructions)
                    * Päringule vastamise tähtaeg (Deadline)
                * Tellimuse andmed (Order information)
                    * Tellimuse ID (Order ID)
                    * Tellimuse tüüp (Order type)
                    * Valdkond
                    * Tähtaeg
                        * In case of interpreting service: Algusaeg and Kestus; and  "Tellimuse viis" (Type): (Kaugtõlge/Kontakttõlge and Address/Link)
                    * Lähtekeel
                    * Sihtkeel
                    * Lähtefailid (if shared)
                    * Maht
                * Päringule vastamine (Responding to the request)
                    * Price - optional field to provide price for the order
                    * Comments (text field)
                    * From this page vendor user can do the following:
                        * User can decline the request. Status is set to declined(Keeldutud) after selecting this option. Here stops the flow for the institution.
                            * Confirmation window is presented to user where user must add a comment before they can decline the request.
                            * Once this happens, External Partner no longer can edit/react/respond to the Request. Additionally, any of the shared files are no longer available for the External Partner. Basically, Request is now closed for the external Vendor.
                            * Respective notification email is sent to Requestor(see email example below) 
                        * If user fails to react to request within the reaction time then the request is automatically set to expired(Aegunud)
                            * Once this happens, External Vendor no longer can edit/react/respond to the order. Additionally, any of the shared files are no longer available for the External Vendor. Basically, Request is now closed for the external Vendor.
                            * Respective notification email is sent to Requestor(see email example below) 
                        * If user accepts the request then corresponding trigger is sent to requestor. 
                            * Additionally, informative message is shown to user: "Päring on vastu võetud ja edastatud tellijale ülevaatamiseks."
                            * Respective notification email is sent to Requestor(see email example below) 
  

### User flow - Managing request responses
* Precondition: Request is created, sent out to external vendors and there are multiple responses from the external vendors.
* Respective email messages are sent to TPM who owns the Request:
    * 1. Request accepted: 
           * Message reference: 19
           * Title: "Tõlketellimuse päring vastu võetud"
           * Message: "Tõlketellimuse päring ${projectID} vastu võetud”

       1. Request declined: 
           * Message reference: 20
           * Title: "Tõlketellimuse päringust keelduti"
           * Message: "Tõlketellimuse päringust ${projectID} keelduti (kasutaja ${Vendor name ID}”

       1. Request expired: 
           * Message reference: 21
           * Title: "Tõlketellimuse päring aegus"
           * Message: "Tõlketellimuse päring ${projectID} aegus”

* TPM logs in to the institution and navigates to Tellimused>Specific order>Sub-order>Specific assignment
* Assignment(e.g. Tõlkimine) page displays the following:
    * Each Vendor is listed with respective statuses, based on their response.
    * TPM can click on the vendor name to expand the additional details:
        * Comments/notes from the vendor (Also comment added in case of the vendor declined the request)
        * Contact details, etc
    * User can now select which vendor will work on the order by selecting one of the . User can select only that vendor who accepted the order.
        * TPM will click on the external vendor name, in modal where comments from the partners are displayed, is also a button: "Määra teostaja ja kinnita päring" (Accept the request response and confirm the request as an order). 
        * Once the selection is made and the order is sent out, Päring flow will stop here.
            * "Teostajad" section will be populated with the data once the partner TPM has assigned the vendor,
        * Notification email is sent to External vendor PM:
            * 1. PM registers the project:
                * Message reference: 11
                * Title: "Tellimus registreeritud"
                * Message:  "Tellimus nr ${projectID} on registreeritud.”

### User flow - External Vendor order management
* Preconditions: Request was accepted by external vendor and Requestor has assigned the order to external vendor
* External vendor TPM receives the notification email:"Tellimus registreeritud"
* External vendor TPM logs to their TV instance and navigates to Tellimused>Specific order
    * External Vendor TPM can now see the order there
    * External Vendor TPM expands the sub-order and lands on the Üldinfo page.
        * System displays the same information as for regular orders:
            * Tähtaeg(deadline) - Date and time
                * In case of interpreting order: Algusaeg, Kestus, Tellimuse: Kontakttõlge/Kaugtõlge and respectively Asukoht/Link.
            * Lähtefailid (Source files) but no option to add additional input files.
            * Option to upload translated files
            * TPM now can assign the order to Vendor 

* External vendor TPM can navigate to Ülesanded, Tõlkimine, Toimetamine and other assignment pages, depending on which assignments were shared by the public institution.(except Ülevaatus, because this is only available for the Requestor OR depending on the workflow type settings used to create the order).
* Only the Vendor who was assigned to the Order can access the Order and see the details. Other Vendors cannot do that.
* The institution who is not the owner of the initial order but is the external vendor, must not see the list of External vendors within the Order. Additionally, External vendors must not be able to create their own requests within the project that was shared with them.
* Once order is completed and all required steps/assignments (ülesanded) are finished (e.g.Tõlkimine marked as Teostatud (done), Toimetamine marked as Teostatud (done)) then respective notification is sent also to Requestor TPM:
    * 1. Project is ready to be reviewed by the client (all the sub-projects of a project have been completed OR the project has been corrected): 
           * Message reference: 12
           * Title: "Tellimus ülevaatamiseks valmis"
           * Message: "Tellimus nr ${projectID} on ülevaatamiseks valmis.” 
* Once the Ülevaatus is done by Requestor TPM and the by Client(Tellija) has accepted the order, the flow stops here for the External Vendor TPM and no changes can be made to the order. Additionally, files included to the project cannot be up-/downloaded anymore.
* All activities done with the order are logged in audit log respective audit log.



