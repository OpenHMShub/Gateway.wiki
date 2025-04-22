**Discovery** is the mobile version of the project, designed for quick access to important information directly from a phone. The app allows users to view data stored in the database without requiring authentication.

Path: `/data/perspective/client/WinterShelterPortal/Discovery`

🔹 Main Tabs: 

* Participants – view registered participants and their details.

* Winter Shelters – browse available winter shelters.

* Providers – see provider info including contacts and addresses.

* Optimized for mobile devices and accessible via browser.

**Available Tabs and Data Sources:** TODO

[Participants](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#participants)

[Participants Detail](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#participants-detail)

[Winter Shelter](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#winter-shelter)

[Winter Shelter Detail](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#winter-shelter-detail)

[Providers](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#providers)

[Providers Detail](https://github.com/OpenHMSHub/Documentation/wiki/Discovery#providers-detail)

***

## Participants
![image](https://github.com/user-attachments/assets/3a459f82-8b5d-481e-b128-5a29734d68ba)

The Participants page is accessible via the Participants button in the bottom menu. It allows users to view a list of all participants registered in the system.

**Path:** `/data/perspective/client/Discovery/`

**Ignition Designer Path:** `Participants/Dashboard/Participant_Dashboard`

**Main Functions:**

* Display a list of all participants.

* See Detail Information about Participants

**Database:**

* Tables accessed by the view: `humans.Human; participant.Participant`

* Stored procedures or named queries:

* 1. `“Participants/Dashboard/ParticipantsDashboardSelect“`

***

### Participants Detail

![image](https://github.com/user-attachments/assets/cfeb496e-4296-4a9a-aa53-b019846188f0)

The Participants Detail page is accessible by clicking on a selected participant from the Participants page. This page provides detailed information about the selected participant, including their case notes and service records.

**Path: **`/data/perspective/client/Discovery/Participants/Detail/{participantId}`

**Ignition Designer Path:** (Discovery) `Participants/Detail/Participant_Detail`

**Main Functions:**

* Display detailed information about the selected participant.

* Show 'Case Notes' related to the participant.

* Display 'Services' records associated with the participant.

**Database:**

* Tables accessed by the view:

* 1. `humans.Human;`

* 2. `participant.Participant;`

* 3. `participant.CaseNotes;`

* 4. `participant.Services;`

* Stored procedures or named queries:

* 1. `“Participants/Personal/PersonalDetailSelect“`

* 2. `“Participants/CaseNotes/CaseNotesDetailSelect“`

* 3. `“Participants/Services/ServicesDetailSelect“`

***

## Winter Shelter

![image](https://github.com/user-attachments/assets/3e6cbb67-2b7a-4f6f-b185-02af26d50b23)

The Winter Shelter page is accessible via the Winter button in the bottom menu. It allows users to view a list of all congregations registered in the system.

**Path:** `/data/perspective/client/Discovery`

**Ignition Designer Path:** `WinterShelter/Dashboard/WinterShelter_Dashboard`

**Main Functions:**

* Display a list of all congregations

* See Detail Information about Shelters

**Database:**

* Tables accessed by the view: 

* 1. `shelter.Location; `

* 2. `Organization.Congregation`

* Stored procedures or named queries:

* 1. `“WinterShelterGlobal/Dashboard/Registrations“ `

***

### Winter Shelter Detail

![image](https://github.com/user-attachments/assets/19a85892-ae02-49b3-9f1d-be94c9ea669a)

The Winter Shelter Detail pag is accessible by clicking on a selected congragation from WINTER page. This page provides detailed information about the selected congregationn

**Path:** `/WinterShelter/Congregations/Detail/:locationId`

**Ignition Designer Path:** `WinterShelter/Detail/WinterShelter_Detail`

**Main Functions:**

* Detail Information about Selected Congregationn

**Database:**

* Tables accessed by the view: 

* 1. `shelter.Location; `

* 2. `organization.Congregation `

***

## Providers

![image](https://github.com/user-attachments/assets/35cdce96-6fe6-49d1-85b8-eec93755bbcc)

The Provider page is accessible via the Proviers button in the bottom menu. It allows users to view a list of all providers registered in the system.

**Path: **`/data/perspective/client/Discovery/Providers`

**Ignition Designer Path:** `Providers/Dashboard/Provider_Dashboard`

**Main Functions:**

* Display a list of all Proviers.

* See Detail Information about Proviers 

**Database:**

* Tables accessed by the view: `organization.Provider `

***

### Providers Detail

![image](https://github.com/user-attachments/assets/09d144fd-a542-40d4-be3c-87b84bdf74a5)

The Providers Detail page is accessible by clicking on a selected provider from the Providers page. This page provides detailed information about the selected provider.

**Path:** `/data/perspective/client/Discovery/Providers/Detail/:trackID/:tab_id`

**Ignition Designer Path:** `Providers/Detail/Provider_Detail`

**Main Functions:**

* Display Detail Information about Provider

**Database:**

* Tables accessed by the view: `organization.Provider `

* Stored procedures or named queries:

* 1. view `“Providers/Preview/Cards/Preview”`
