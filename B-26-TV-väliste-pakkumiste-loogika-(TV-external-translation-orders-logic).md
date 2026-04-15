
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
* As a TPM, navigate to translation order page and under the sub-order
* System displays the translation order sub-page containing the following sub-pages: Üldinfo, Päring, Tõlkimine, Toimetamine, Ülevaatus
* Navigate to Päring
    * Päring page can be accessed with the following privileges:
        * Päringute manageerimine - Full permissions to modify everything on the page
        * Päringutele vastamine - Users who can see the request with limitations (see the new permission description below), can accept/decline the request. 
* Päring page contains the following functionality
    * In case of Written translation order:
        * List of activities required to be done for the order: Tõlkimine, Toimetamine. (Ülevaatus is not added to the list because Ülevaatus will be done by the Public institution TPM)
        * Tähtaeg - date and time
            * In case of Verbal translation, Tähtaeg is not shown. Instead, Algusaeg and Kestus are shown
            * In case of Verbal translation, Asukoht and address/Link are shown.
        * Erijuhised päringu kohta - Request special instructions (textbox)
        * Lähtefailid - Same files that are included in the order. 
            * Additionally, option to exclude/hide the fails from the Päring. Must be possible to select one by one which ones are included and which ones are not. By default, all files are excluded/hidden.
            * Option to add more files
        * Option to add institutions that are going to receive the request(Päring)
            * It shall be similar list as we have for vendors selection (from database). Columns: Asutuse nimi (Institution name),Meil (Email address)
            * The list contains representatives from other institutions
            * Informative text: "Vali partnerid, kellele tahad saata päringu"
            * TPM can select one or multiple partners
        * After selecting the desired partners:
            * Numbered list of selected partners is displayed with the following columns: Institutsiooni nimi, Mail, Staatus (possible statuses: Päring saadetud (Request sent), Aegunud (Expired), Keeldutud (Declined), Ootel (Pending))
            * TPM can delete selected partners from the Päring list
            * TPM can re-order the selected partners (drag and drop)
        * TPM is able to select whether to send out the request to all Institutions at the same time or using cascade mode: (introduce toggle or something like this to choose between 2 options.)
            * TPM selects the option to send out request to all institutions at the same time:
                * Page displays an option to set "Pakkumisele vastamise tähtaeg" - Date and time when the reply is expected.
            * TPM selects the option to send out request in cascade mode
                * Page displays an option to define reaction time in minutes (30,60,120,180)
                    * Reaction time counter starts as soon as the request for orders are sent out to institution
                    * Reaction time counter stops as soon as the institution has accepted the request (päring)
                    * Reaction time counter restarts when the order request is declined or is overdue. In this case, the order request is sent to the next partner in the list.
        * TPM can define "Maht" - same option as we have in "Tõlkimine" page but without "Teostaja" row.
* Once all details are defined, TPM can send out the order by clicking: "Saada tellimus partneritele" (Button under each sub-order)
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
* External institution logs in and has permissions to see and respond the requests (permission: Päringutele vastamine is enabled)
* User navigates to Tellimused page and opens an order where Päring is added to. 
    * User is presented the same Order details page:
        * Initial "Tellija andmed (Client data)" are all hidden and never revealed. Can we add Institution TPM details there instead of tellija details?
        * Tõlkekorraldaja andmed are visible (replaced with internal TPM?)
        * Tellimuse andmed are visible but not editable
        * User is not able to modify the order, also user cannot cancel the order or forward the order to another TPM.
* User navigates to sub-order (expands the sub-order for more details):
    * User lands on Päringud page, other pages (such as Üldinfo, Tõlkimine, Toimetamine, Ülevaatus, etc) are all hidden.
    * Päringud page will display the following:
        * List of activities required to be done for the order: Tõlkimine, Toimetamine. (Ülevaatus is not added to the list because Ülevaatus will be done by the client)
        * Tähtaeg - date and time
            * In case of Verbal translation, Tähtaeg is not shown. Instead, Algusaeg and Kestus are shown
            * In case of Verbal translation, Asukoht and address/Link are shown.
        * Erijuhised päringu kohta - Request special instructions (textbox)
        * Lähtefailid - Only included if included in initial request.
        * No option to add institutions
        * Reaction deadline - date/time when request is expected to be responded
            * In case of cascade mode, reaction time is presented
        * User cannot see any other partners the request was sent to
        * User is able to define Maht
        * User is able to add a comment/notes in textbox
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

* TPM logs in to the institution and navigates to Tellimused>Specific order>Sub-order>Päring page
* Päring page displays the following:
    * Each Partner is listed with respective statuses, based on their response.
    * Each Partner have an audit log button next to them, which reveals the following options:
        * Audit logs from the Partner system that are related to this specific project order:
            * Information must be logged the similar manner as for regular audit logs.
        * Similar functionality must be supported for filtering and downloading the logs
    * TPM can click on the partner name to expand the additional details:
        * Comments/notes from the external partner (Also comment added in case of the partner declined the request)
        * Maht defined by the external partner
    * User can now select which partner will work on the order by selecting one of the partners. User can select only that partner who accepted the order.
        * Once the selection is made and the order is sent out, Päring flow will stop here.
        * Notification email is sent to External Partner PM:
            * 1. PM registers the project:
                * Message reference: 11
                * Title: "Tellimus registreeritud"
                * Message:  "Tellimus nr ${projectID} on registreeritud.”

### User flow - External partner order management
* Preconditions: Request was accepted by external partner and Requestor has assigned the order to external partner
* External partner TPM receives the notification email:"Tellimus registreeritud"
* Important is that the system does not assign any vendors automatically to any of the orders. **DO WE WANT THIS OR NOT?**
* External partner TPM logs to TV instance and navigates to Tellimused>Specific order
    * External Partner TPM can see the same Order details pages as previously when in Request(Päring) flow.
    * External Partner TPM can now assign the order to specific TPM within the institution.
* External partner TPM expands the sub-order and lands on the Üldinfo page.
    * System displays the same information as for regular orders:
        * Tähtaeg(deadline) - Date and time
            * In case of Verbal translation order: Algusaeg, Kestus, translation type: Kontakttõlge/Kaugtõlge and respectively Asukoht/Link.
        * Lähtefailid (files) but no option to add additional input files.
        * Option to add translated files
* External partner TPM can navigate to Päring page but nothing can be changed there. Important is that External partner TPM can see only their own information in Päring page. No information about other external partners can be shared there. 
* External partner TPM can navigate to Tõlkimine, Toimetamine and other pages (except Ülevaatus, because this is only available for the Requestor)
    * External partner can now manage the translation order activities by assigning Vendors to specific tasks. The system must behave the same way as for the regular orders within the public institution.
* Once order is translated and all required steps are finished (Tõlkimine marked as Done, Toimetamine marked as Done) then respective notification is sent also to Requestor TPM:
    * 1. Project is ready to be reviewed by the client (all the sub-projects of a project have been completed OR the project has been corrected): 
           * Message reference: 12
           * Title: "Tellimus ülevaatamiseks valmis"
           * Message: "Tellimus nr ${projectID} on ülevaatamiseks valmis.” 
* Once the Ülevaatus is done by Client has accepted the order, the flow stops here for the External Partner TPM and no changes can be made to the order. Additionally, files included to the project cannot be accessed anymore.
* All activities done with the order are logged in audit log and shared with the Requestor instance!


## Audit

### Introduction:

Requirement is that all activities done with requests and orders by external partner, must be logged to the system and must be accessible by public institution users, who need to access such logs any point of time. Therefore the goal is to make such audit logs available in public institution.

### General behaviour
* Public institution creates a request or an order, and shares is with external institutions
* As soon as any user opens the requests or does any activities with the request, it must be logged in audit log and shared with the institution who owns the request. Audit logs must be shared only with the institution who owns the request.
* Only user with the following permissions can access and manage the audit logs:
    * Audit logide vaatamine
    * Audit logide exportimine

### External audit logs page
* External Partner Audit logs shall be available in Logid page. 
* Audit logs page shall provide an option to search by using Project ID
* It must be possible to distinguish whether external partner user did any activities in Request(Päring) or in Tellimus(Order). All project related external activities must be logged. (Same way as the activities are logged for internal users)
* If user navigates to Tellimused page then next to Tellimus ID, system displays a button to Audit logs. If user clicks on it then user is navigated to Logid page, system pre-fills the search with Project ID and executes search automatically. So that user is presented the audit logs from that particular project.





