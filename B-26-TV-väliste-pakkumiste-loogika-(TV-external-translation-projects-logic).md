
# Requesting projects from external vendors (Tellimuse päring välistelt teostajatelt)

## Introduction
Only some **public institutions** assign projects exclusively to their internal in-house vendors (Teostajad); some public institutions assign to both internal in-house vendors and also to external vendors (other public institutions and language service companies); and some public institutions assign projects exclusively to external vendors (they don’t have in-house vendors). In order to accommodate the need to differentiate in-house vendor (a single private person) and external vendor (a team of one or more private persons) user types, new type of institution is added to Tõlkevärav: **external vendor institution**.
In case of external vendors, there is a separate flow to assign projects to and request projects from the external vendors. Below are descriptions of the flow and details on how to assign projects to external vendors.

**Terms:**   
* TPM (Tõlkekorraldaja)   
* Tellimus (Project): also named "translation order", "order" and "translation project" in related documentation.   
* Alam-tellimus (Sub-project): a sub-project and its task(s) can be assigned to in-house vendors (teostaja) and/or to external vendor (väline teostaja).    
* Task (Ülesanne): a sub-projects task can be assigned to in-house vendors (teostaja) and/or to external vendor (väline teostaja).  
* Teostaja (Vendor): a in-house user that is added to an institutions vendor database (Teostajate andmebaas).   
* Väline teostaja (External vendor): another public institution OR external vendor institution with its own instance of Tõlkevärav; these institutions have their own in-house vendors (teostajad).

## Project request (Tellimuse päring)

### Description
Public institutions TV provides a functionality to send translation project request to external vendor institutions and other public institutions. The institutions who receives the project request can either accept the project or decline it. On agreement, the actual project will be shared with them, which enables the external institution to see the details of the project, access TMs, manage the project (assign vendors; download-upload files; translate, edit, deliver the project; etc all project related activities). Once the project is completed by the assigned institution (sub-project status is "Teostatud"), project is also updated on the original requestor (public institution instance) side. 

### User flow: sending out new request (päring)
* Precondition: both public institution and external vendor institution have their own TV institution instance.

* Create new translation project that contains one or multiple sub-projects and its task(s). Sub-project tasks are dependant on the project workflow type (Tellimuse tüüp): https://github.com/keeleinstituut/tv-wiki/wiki/2.-Klassifikaatorid,-baasfunktsionaalsus-(Klassifikaatorite-haldus-ja-k%C3%B5ige-vajalikumaid-klassifikaatorid)#14-project-type-tellimuse-t%C3%BC%C3%BCp) e.g. tõlkimine, toimetamine, ülevaatus)
* As a TPM, navigate to translation project page and open its sub-project
* System displays the sub-projects page containing the following task tabs: "Üldinfo" (General info) and one or more "Task(s)" (Ülesanne). A sub-project's task tabs can look like this: "Üldinfo", "Tõlkimine", "Toimetamine", "Ülevaatus" etc.
* Navigate to the first task page: "Tõlkimine" or "Toimetamine" etc.
* If TPM wants to ask quote for the whole project (all sub-projects and its tasks) then they must send request (päring) for each task separately.
    * Task page contains the exact functionality as is but additionally, there is a new button "Koosta päring", next to existing "Lisa andmebaasist" button.
        * "Koosta päring" button is available for clicking only if there are no in-house vendors assigned to this task. 
        * "Koosta päring" button is available for clicking only if user has "Päringute haldamine" privilege.
        * Clicking on the "Koosta päring" button will display the following functionality:
            * Informative text: "Vali välised teostajad, kellele soovid päringu saata."
            * List of vendors (Välised teostajad) a TPM can select from:
                * The list contains the list of all institutions that are marked as vendors in External Vendors (Välised teostajad) page.
                * TPM can select one or multiple vendors from the list.
                * Vendors list includes these columns: "Organisatsiooni nimi" (Name of the institution), "Meil" (Institution email), "Maksumus" (Price)
                * TPM can reorder/change the send out priority in the selected vendor list.
                * TPM can remove selected vendors. 
                * TPM can choose to send out the request in cascade mode. If this mode is not selected then request will be sent out to every vendor selected at once.
                    * If cascade mode is selected then TPM can define the reaction time in minutes (15, 30, 60, 120, 180, 240).
                        * Reaction time counter starts as soon the request is sent out to external vendor.
                        * Reaction time counter stops as soon as any of the external vendor has accepted the request (päring).
                        * Reaction time counter restarts when the request is declined or is overdue. In this case, the request is sent to the next vendor institution in the list.
                    * If cascade mode is not selected then TPM can define the request response deadline manually ("Päringule vastamise tähtaeg") in date/time format. This field can be left empty (no deadline is set).
            * "Erijuhised päringu kohta" -TPM has option to describe the project request special instructions (textbox for max 1800 characters). 
            * Option to choose whether project files are included(shared) with the request or not.
            * Option to upload files to include with the request. Uploaded files will be listed on the same page. 

            * Dropdown (Title - "Vali hinnastamise mudel") to select the pricing model from the following options:
                * Pricing based on the external vendor price list ("Teostajapõhine hinnastamine")
                    * System will display an option to define Unit("Ühik"), Price ("Ühiku väärtus"), Volume ("Kogus"). In case price is defined then it will be taken into account only for those external vendors who do not have price defined for corresponding language pair and skill. Other external vendors prices must not be affected.
                * Fixed price ("Fikseeritud hind")
                    * System will display an option to insert fixed price in a text field. If fixed price is specified then it overrides the prices calculated based on the external vendors price list.
                * Ask for a price ("Küsi hinda")
                    * System will display an option to define Unit("Ühik"), Volume ("Kogus"). If this option is selected then price will be not shared with the external vendors. Only unit and volume are shared.
            
        * After defining the pricing model, user can navigate to next page (by clicking on "Edasi" button) where the system displays the summary of the request: 
            * List of external vendors and their prices (if defined). User can re-order the external vendors again for cascade mode.
        * After selecting the desired external vendor(s) and defining all other project details, system sends out the requests after clicking "Saada päring", and navigates the TPM user to the previous page where the system displays the following:
            * New section appears in corresponding task page, below the "Teostajad" list: "Päringud välistele teostajatele" (Requests to External Vendors)
                * List of requests created for the task is displayed with request statuses:
                    * Requests are in order of creation date, newest first
                    * Request list columns: Request ID, Status
                        * Possible statuses: "Aktiivne" (Active request, sent out and ongoing), "Lõppenud" (Finished, response time is over), "Tühistatud" (Cancelled, request was cancelled).
                * If user clicks on the request then request will be expanded revealing request details: List of external vendors to who the request was sent to,  with the following columns: "Organisatsiooni nimi", either "Reageerimise aeg"(Reaction time) or "Päringule vastamise tähtaeg" (Request deadline) "Staatus" (possible statuses: "Päringule vastatud" (Responded to request), "Aegunud" (Expired), "Keeldutud" (Declined), "Ootel" (Pending), "Aktsepteeritud" (Accepted), "Tühistatud" (Cancelled))
            * Following notification email is sent out all the partners:
               1. New request is received: 
                   * Message reference: 18
                   * Title: "Uus tõlketellimuse päring"
                   * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}. Vastamiseks tuleb logida Tõlkeväravasse."

 

### User flow - Receiving request (Päring)
* Precondition: Project request is created and sent out to external vendors.
* Email notification is sent to external vendor institution email:
    * 1. New request is received: 
           * Message reference: 18
           * Title: "Uus tõlketellimuse päring"
           * Message: "Teile on saadetud uus tõlketellimuse päring nr ${projectID}. Vastamiseks tuleb logida Tõlkeväravasse."
* External vendor institution user logs in to their instance and has permissions to see and respond the requests (privileges: "Päringute vaatamine" and "Päringutele vastamine" are enabled).
* User navigates to "Tellimused" sub menue page called "Päringud" (requests)
    * User is presented "Päringud" page containing the following:
        * Title: "Päringud" with tooltip "?" enabling user to learn about the page.
        * Filtering options based on the request statuses: "Päringule vastatud" (Responded to request), "Aegunud" (Expired), "Keeldutud" (Declined), "Ootel" (Pending), "Aktsepteeritud" (Accepted)
        * Search field enabling user to search requests by Project ID, Requestor name, Project type, Request reply deadline
        * List of requests with following columns:
            * Tellimuse ID (Project ID)
            * Tellija (Requestor name (institution name))
            * Meil (Requestor institution contact email (TPM email))
            * Tellimuse tüüp (Project type)
            * Keelesuunad (Language pair or language in case of verbal translation)
            * Staatus (Request status)
            * Päringule vastamise tähtaeg (request reply deadline)
                * If "Päringule vastamise tähtaeg" is set then we we just show the date and time
                * If reaction time is set then the system calculates the date and time based on the time when the request was sent out and what is the reaction time set. (e.g. Request was sent out 15.04.2026 13.00 and reaction time is set to 60 min then "Päringule vastamise tähtaeg" = 15.04.2026 14.00)

        * User opens newly created request and system navigates user to selected Päring page:
            * Päringu detailid (Request details)
                * Päringu andmed (Requestor information)
                    * Nimi (Requestor name)
                    * Asutus (institution name)
                    * Meil (institution email)
                    * Telefon (institution phone nr)
                    * Erijuhised päringu kohta (Request special instructions)
                    * Päringule vastamise tähtaeg (Deadline)
                    * Staatus (Status of the request)
                    * Tellija kommentaar (non-editable text field where reason for not accepting the offer is displayed)
                * Tellimuse andmed (Project information)
                    * Tellimuse ID (Project ID)
                    * Tellimuse tüüp (Project type)
                    * Valdkond
                    * Tähtaeg
                        * In case of interpreting service: "Algusaeg" and "Kestus"; and "Tellimuse viis" (Type): (Kaugtõlge/Kontakttõlge and Address/Link)
                    * Lähtekeel
                    * Sihtkeel
                    * Lähtefailid (if shared)
                    * Maht
                * Päringule vastamine (Responding to the request)
                    * Price - optional field to provide price for the Project
                    * Comments (text field for inserting comments for the requestor)
                    * From this page vendor user can do the following:
                        * User can decline the request. Status is set to "Keeldutud" (declined) after selecting this option. Here stops the flow for the institution. 
                            * Confirmation window is presented to user where user must add a comment before they can decline the request.
                            * Once this happens, External Partner no longer can edit/react/respond to the Request. Additionally, any of the shared files are no longer available for the External Partner. Basically, Request is now closed for the external vendor.
                            * Respective notification email is sent to Requestor (see email example below) .
                        * If user fails to react to request within the reaction time then the request is automatically set to "Aegunud" (expired)
                            * Once this happens, external vendor no longer can edit/react/respond to the project request. Additionally, any of the shared files are no longer available for the external vendor. Basically, Request is now closed for the external vendor.
                            * Respective notification email is sent to the requestor (see email example below). 
                        * If user accepts the request then corresponding trigger is sent to requestor. 
                            * Additionally, informative message is shown to user: "Päring on vastu võetud ja edastatud tellijale ülevaatamiseks."
                            * Respective notification email is sent to the requestor (see email example below). 
  

### User flow - Managing request responses
* Precondition: Request is created, sent out to external vendors and there are multiple responses from the external vendors.
* Respective email messages are sent to TPM who owns the Request (tõlkekorraldaja):
    * 1. Request accepted: 
           * Message reference: 19
           * Title: "Tõlketellimuse päring vastu võetud"
           * Message: "Tõlketellimuse päring nr ${projectID} on vastu võetud.”

       1. Request declined: 
           * Message reference: 20
           * Title: "Tõlketellimuse päringust keelduti"
           * Message: "Tõlketellimuse päringust nr ${projectID} keelduti (kasutaja ${Vendor name ID}).”

       1. Request expired: 
           * Message reference: 21
           * Title: "Tõlketellimuse päring aegus"
           * Message: "Tõlketellimuse päring nr ${projectID} aegus.”

* TPM logs in to the institution and navigates to Tellimused/Projects>Specific Project>Sub-project>Specific task
* Task (e.g. Tõlkimine) page displays the following:
    * Each Vendor is listed with respective statuses, based on their response.
    * TPM can click on the external vendors list section to open up the "Vali välised teostajad, kellele soovid päringu saata." modal to see additional details:
        * TPM cannot select new vendors to send the request again after the initial request is sent out.
        * TPM can see the comments/notes from the vendor (Also comment added in case of the vendor declined the request)
        * Vendor contact details (External vendor TPM name, email, phone), etc
    * User can now select which vendor will work on the Project by selecting one of them. 
            * Next to each vendor details, there is a comments field (${cancellationComment}) that is mandatory for TPM to fill for the External vendors who were not chosen for the order. This field fill be pre-filled with the following text: "Konkureeriva partneri pakkumus osutus valituks". This field cannot be left empty.
            * TPM must select one of the external vendors in order to proceed with the following: 
            * There is also a button: "Vormista päring tellimuseks" (Accept the request response and confirm the request as a Project). 
        * Once the selection is made and the Project is sent out, "Päring" flow will stop here.
            * "Teostajad" section will be populated with the data once the partner TPM has assigned the vendor
        * Notification email is sent to External vendor institution email address:
            * 1. PM assigns the assignment to external vendor:
                * Message reference: 26
                * Title: "Tellimus määratud"
                * Message:  "Sulle on määratud tellimus nr ${$taskExtId}.”
        * Notification email is sent out to all other External vendors who **accepted** and **responded** to the request but did not get picked for the order:
            * If offer was not accepted:  
                * Message reference: 2
                * Title: "Sinu pakkumus ei osutunud valituks"
                * Message: "Pakkumus nr ${projectID} ei osutunud valituks. Põhjus: ${cancellationComment}."

### User flow - External Vendor Project management
* Preconditions: Request was accepted by external vendor and requestor has assigned the project to external vendor
* External vendor TPM receives the notification email: "Tellimus registreeritud"
* External vendor TPM logs to their TV instance and navigates to Tellimused/Projects>Specific Project
    * External Vendor TPM can now see the assigned project there
    * External Vendor TPM expands the sub-project and lands on the Üldinfo page.
        * System displays the same information as for regular projects:
            * Tähtaeg (deadline) - Date and time
                * In case of interpreting Project: Algusaeg, Kestus, Tellimuse: Kontakttõlge/Kaugtõlge and respectively Asukoht/Link.
            * Lähtefailid (Source files) but no option to add additional input files.
            * Option to upload translated files.
            * TPM now can assign the Project to their own TV instance in-house vendor. 

* External vendor TPM can navigate to "Tõlkimine", "Toimetamine" and other tasks pages, depending on which assignments were shared by the public institution (except "Ülevaatus", because this is only available for the Requestor TPM OR depending on the workflow type settings used to create the Project).
* Only the vendor who was assigned to the project can access the project and see the details. Other vendors cannot do that.
* The institution who is not the owner of the initial project but is the external vendor, must not see the list of external vendors within the project. Additionally, external vendors must not be able to create their own requests within the project that was shared with them.
* Once a project is completed and all required tasks (ülesanded) are finished (e.g. Tõlkimine marked as Teostatud (done), Toimetamine marked as Teostatud (done)) then respective notification is sent also to requestor TPM:
    * 1. Project is ready to be reviewed by the requestor (all the sub-projects of a project have been completed OR the project has been corrected): 
           * Message reference: 12
           * Title: "Tellimus ülevaatamiseks valmis"
           * Message: "Tellimus nr ${projectID} on ülevaatamiseks valmis.” 
* Once the Ülevaatus is done by Requestor TPM and the by Client(Tellija) has accepted the Project, the flow stops here for the External Vendor TPM and no changes can be made to the Project. Additionally, files included to the project cannot be up-/downloaded anymore.
* All activities done with the Project are logged in audit log respective audit log.


### User flow - Cancelling request
* Precondition: Request is created. Does not matter if it is sent out already and deadline is overdue.
* TPM navigates to Tellimused and opens up a project that has request created and sent out
* System displays a button: "Tühista päring" (Cancel request) (Button is not available only in case the project is marked as Finished/Done. 
* TPM clicks on the button which will trigger the following:
    * System will display a modal where they need to confirm the cancellation and fill in the comment field.
    * Request is cancelled.
    * Request is marked as cancelled for the external vendors in Päringud page. All previously shared files are made unavailable for the external vendor.
    * All external vendors the request was sent to, will receive a notification email:
        * 1. If request was deleted/cancelled:  
            * Message reference: 2
            * Title: "Päring tühistati"
            * Message: "Päring nr ${projectID} tühistati. Tühistamise põhjus: ${cancellationComment}"
    * If the request was successful and order was shared with the external vendor then it will be removed from external vendor list in case the order was not yet finished by the external vendor.
        * If the order is removed from the external vendor list then email notification is sent to external vendor TPM and Vendor, if Vendor was assigned to the project:
            * 1. If project is canceled:  
                * Message reference: 2
                * Title: "Tellimus tühistatud"
                * Message: "Tellimus nr ${projectID} on tühistatud. Tühistamise põhjus: ${cancellationComment}”
