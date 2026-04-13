# TV instance restrictions for private sector companies

## Problem description
We want to ensure that private companies will use TV for only managing public sector orders and not any private sector work. We want to avoid the situation that private sector companies start using TV as their own translation management tool for private orders and work. In order to do that, we need to find a way to limit what private sector companies can do within the system.

## Possible solution
* Each public company will have their dedicated TV instance with full functionality
* Each private sector company will have their dedicated tv instance with limited functionality




# External translation requests (Välise tõlke päring)

## Introduction
Although, public institutions have their own internal translators, often it happens that additional help is needed. In order to accommodate the need for translations, external companies are included. 
In case of external translations, there is a separate flow to include the private translation companies. The following chapters are describing the flow and details of including external translation companies.

## Translation request (Tõlke päring)

### Description
Public institutions TV provides a functionality to send translation order request to private and public companies. The ones who received the request can either accept the work or decline it. On agreement, the actual order will be shared with them, which enables the translation company to see the details of the order, access TM, manage the translation order (add Vendors, translate, deliver the order). Once the order is finished on the side of translation company, order is also updated on the requestor (public instance) side. 

### User flow - Sending out new Request(päring)
* Precondition: Both public institution and private translation company have their own TV institution

* Create new translation order that contains multiple activities (tõlkimine, toimetamine, ülevaatus)
* As a TPM, navigate to translation order page and under the sub-order
* System displays the translation order sub-page containing the following sub-pages: Üldinfo, Päring, Tõlkimine, Toimetamine, Ülevaatus
* Navigate to Päring
    * Päring page can be accessed with the following privileges:
        * Päringute manageerimine - Full permissions to modify everything on the page
        * Päringutele vastamine - Users who can see the request with limitations (see the new permission description below), can accept/decline the request. 
* Päring page contains the following functionality
    * In case of Written translation order:
        * List of activities required to be done for the order: Tõlkimine, Toimetamine. (Ülevaatus is not added to the list because Ülevaatus will be done by the client)
        * Tähtaeg - date and time
            * In case of Verbal translation, Tähtaeg is not shown. Instead, Algusaeg and Kestus are shown
            * In case of Verbal translation, Asukoht and address/Link are shown.
        * Erijuhised päringu kohta - Request special instructions (textbox)
        * Lähtefailid - Same files that are included in the order. 
            * Additionally, option exclude the fails from the Päring. Must be possible to select one by one which ones are included and which ones are not. By default, all files are excluded.
            * Option to add more files
        * Option to add institutions that are going to receive the request(Päring)
            * It shall be similar list as we have for vendors selection (from database). Columns: Name, Institution name
            * The list contains representatives from other institutions (how to define it?)
            * Informative text: "Vali partnerid, kellele tahad saata päringu"
            * TPM can select multiple partners
        * After selecting the desired partners:
            * Numbered list of selected partners is displayed with the following columns: Nimi, Institutsiooni nimi, Staatus (possible statuses: Päring saadetud, Aegunud, Keeldutud, Ootel)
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
 

### User flow - Receiving request (Päring)
* Precondition: Translation order request is created and sent out to institutions
* External institution logs in and has permissions to see and respond the requests (permission: Päringutele vastamine is enabled)
* User navigates to Tellimused page and opens an order where Päring is added to. 
    * User is presented the same Tellimuse detailid page:
        * Tellija andmed are all hidden and never revealed. Can we add Institution details there instead of tellija details?
        * Tõlkekorraldaja andmed are visible (replaced with internal TPM?)
        * Tellimuse andmed are visible but not editable
        * User is not able to modify the order, also user cannot cancel the order or forward the order to another TPM.
* User navigates to sub-order:
    * User is lands on Päringud page, other pages (such as Üldinfo, Tõlkimine, Toimetamine, Ülevaatus, etc) are all hidden.
    * Päringud page will display the following:
        * List of activities required to be done for the order: Tõlkimine, Toimetamine. (Ülevaatus is not added to the list because Ülevaatus will be done by the client)
        * Tähtaeg - date and time
            * In case of Verbal translation, Tähtaeg is not shown. Instead, Algusaeg and Kestus are shown
            * In case of Verbal translation, Asukoht and address/Link are shown.
        * Erijuhised päringu kohta - Request special instructions (textbox)
        * Lähtefailid - Only included if included in initial request.
        * No option to add institutions
        * Reaction deadline - date/time when request is expected to be responded
            * In case of cascade mode, same reaction time is presented
        * User cannot see any other partners the request was sent to
        * User is able to define Maht
        * User is able to add a comment/notes in textbox
        * User can decline the request. Status is set to declined(Keeldutud) after selecting this option. Here stops the flow for the institution.
            * Confirmation window is presented to user where user must add a comment before they can decline the request.
        * If user fails to react to request within the reaction time then the request is automatically set to outdated(Aegunud)
        * If user accepts the request then corresponding trigger is sent to requestor. 
            * Additionally, informative message is shown to user: "Päring vastu võetud ja edastatud kliendile."







